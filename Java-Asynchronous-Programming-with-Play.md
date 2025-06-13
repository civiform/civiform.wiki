# (In Progress)

In CiviForm, controllers and functions handling requests from applicants or trusted intermediaries are [implemented asynchronously](#async-request-handling). Because we build CiviForm to scale to high [QPS](https://en.wikipedia.org/wiki/Queries_per_second) on the applicant side, we need to run this code asynchronously to handle that scale, or else the main application threads would get blocked waiting for slow functions like database queries to return and result in poor performance.

Writing Java asynchronous code is rather complex, and understanding how it works within the Play Framework adds a level of complexity on top of that. This aims to be a reference guide on how we use Java's `CompletionStage`/`CompletableFuture` mechanism with the Play Framework, but is not exhaustive of everything you can do with this.

## Additional Resources
* [Asynchronous programming with Akka and Actors, in Play Framework](https://medium.com/beyond/asynchronous-programming-with-akka-and-actors-in-play-framework-98d779e94b22)
* [Baeldung Guide to CompletableFuture](https://www.baeldung.com/java-completablefuture)
* [Play docs - Java Async](https://www.playframework.com/documentation/3.0.x/JavaAsync)
* [Play docs - Pekko](https://www.playframework.com/documentation/3.0.x/JavaPekko)
* [Java docs - CompletableFuture](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

## Setting the Stage

The Play Framework utilizes [Pekko](https://www.playframework.com/documentation/3.0.x/JavaPekko) (formerly called Akka) to use an "Actor Model" for doing things asynchronously. If you read the docs, you might be scratching your head thinking "what does that even mean?". Think about it like a more traditional thread pool. You want to run a function asynchronously, you spawn a new thread to go run that function and then optionally process the result when it's finished. Pekko adds a layer of abstraction to this so you can say "Hey Pekko, here's my function I want you to go run, go do it and get back to me when you're finished." You don't have to set up the thread yourself, manage the thread's lifecycle, worry about using a volatile variable or mutex to write results back safely to the main thread, or any of that dirty business. Pekko just does it all for you.

Play has a mechanism called an `Execution Context`. Essentially what this boils down to is that each execution context has its own thread pool that Pekko manages. When you use Java's asynchronous functions to run in a particular execution context, Pekko handles getting a thread from that thread pool, running the code on a thread in that pool, and fetching and returning the result.

Play has a `ClassLoaderExecutionContext` by default. But you can also create your own custom execution contexts, [which we do in CiviForm](https://github.com/civiform/civiform/blob/main/server/app/repository/DatabaseExecutionContext.java).
* `ClassLoaderExecutionContext` - What we use to run most things asynchronously
* `DatabaseExecutionContext` - Used by repository functions for making database queries
* `DurableJobExecutionContext` - Used by [Durable Jobs](#Durable-Jobs) for executing in the background
* `ApiBridgeExecutionContext` - For executing API Bridge functions (coming soon)

## Asynchronous stages

At a very base level, to run something asynchronously, you can pass a function (an existing one or a lambda) into [runAsync](#runAsync) or [supplyAsync](#supplyAsync). Once that completes, you can then chain additional "stages" off of that original action by using a handful of different functions, depending on if you need to handle the output of the previous stage or not, or possibly the output of multiple stages.

`CompletableFuture` is an implementation of the `CompletionStage` interface. In fact, it is the only implementing class. `CompletionStage` could be used for implementing your own asynchronous library if you enjoy pain for some reason. Within CiviForm code, we have some functions that return a `CompletionStage` rather than a `CompletableFuture` (TODO: Why do we do this?). As such, you may need to use `.toCompletableFuture()` if you need to return or operate on a `CompletableFuture`.

## runAsync - run something and don't return a value

When you just need to run a chunk of code, and you don't need to get any results back, use `runAsync`. [CiviForm Example](https://github.com/civiform/civiform/blob/495f571bbcfdb294992d0da327ff89d3eef03ddb/server/app/services/applicant/ApplicantService.java#L639-L649)

```
CompletableFuture<Void> future = CompletableFuture.runAsync(
  () -> {
    // Do some things here
  }, classLoaderExecutionContext);
```

## supplyAsync - run something and return a value

When you need to run a chunk of code and return its value, use `supplyAsync`. [CiviForm Example](https://github.com/civiform/civiform/blob/495f571bbcfdb294992d0da327ff89d3eef03ddb/server/app/repository/QuestionRepository.java#L68-L78)

```
CompletableFuture<String> future = CompletableFuture.supplyAsync(
  () -> {
    return "hello!";
  }, classLoaderExecutionContext);
```

### thenRunAsync

When you need to run a chunk of code after a previous stage completes, you don't need the use return values from the previous stage, and you don't want to return anything from this one, use `thenRunAsync`. [CiviForm Example](https://github.com/civiform/civiform/blob/fa4b8ce484cb0367c27f218cf35c8156f519b45d/server/app/services/applicant/ApplicantService.java#L655) (Note, no longer in the codebase)

```
CompletableFuture<Void> future1 = CompletableFuture.supplyAsync(
  () -> {
    // Do some stuff
  }, classLoaderExecutionContext);

CompletableFuture<Void> future2 = future1.thenRunAsync(
  () -> {
    // Do some more stuff
  }, classLoaderExecutionContext);
```

### thenAcceptAsync

When you need to run a chunk of code after the previous stage completes, you want to use the output of the previous stage, and not return anything from this stage, use `thenAcceptAsync`. [CiviForm Example](https://github.com/civiform/civiform/blob/eb3c18096c7a54e96ae4f1805634a422cb52ace0/server/app/services/applicant/ApplicantService.java#L853)

```
CompletableFuture<String> future1 = CompletableFuture.supplyAsync(
  () -> {
    return "hi!";
  }, classLoaderExecutionContext);

CompletableFuture<Void> future2 = future1.thenAcceptAsync(
  (s) -> {
    if(s.equals("hi!")) {
      // Yay!
    } else {
      // Boo!
    }
  }, classLoaderExecutionContext);
```

## thenApplyAsync

When you need to run a chunk of code after the previous stage completes, you want to use the output of the previous stage, and you want to return a value from this stage, use `thenApplyAsync`. [CiviForm Example](https://github.com/civiform/civiform/blob/25321efd730e9c8f2fec7bb450353a2b1c823323/server/app/controllers/admin/AdminProgramPreviewController.java#L64)

```
CompletableFuture<String> future1 = CompletableFuture.supplyAsync(
  () -> {
    return "hi";
  }, classLoaderExecutionContext);

CompletableFuture<String> future2 = future1.thenApplyAsync(
  (s) -> {
    return s + "there!";
  }, classLoaderExecutionContext);

// Another example
CompletableFuture<String> future2 = future1.thenApplyAsync(String::toLowerCase, classLoaderExecutionContext).toCompletableFuture();
```
