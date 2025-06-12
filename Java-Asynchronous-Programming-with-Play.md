# (In Progress)

In CiviForm, controllers and functions handling requests from applicants or trusted intermediaries are [implemented asynchronously](#async-request-handling). Because we build CiviForm to scale to high [QPS](https://en.wikipedia.org/wiki/Queries_per_second) on the applicant side, we need to run this code asynchronously to handle that scale, or else the main application threads would get blocked waiting for slow functions like database queries to return and result in poor performance.

Writing Java asynchronous code is rather complex, and understanding how it works within the Play Framework adds a level of complexity on top of that. This aims to be a reference guide on how we use Java's `CompletionStage`/`CompletableFuture` mechanism with the Play Framework, but is not exhaustive of everything you can do with this.

## Additional Resources
* [Asynchronous programming with Akka and Actors, in Play Framework](https://medium.com/beyond/asynchronous-programming-with-akka-and-actors-in-play-framework-98d779e94b22)
* [Play docs - Java Async](https://www.playframework.com/documentation/3.0.x/JavaAsync)
* [Play docs - Pekko](https://www.playframework.com/documentation/3.0.x/JavaPekko)

## Setting the Stage

The Play Framework utilizes [Pekko](https://www.playframework.com/documentation/3.0.x/JavaPekko) (formerly called Akka) to use an "Actor Model" for doing things asynchronously. If you read the docs, you might be scratching your head thinking "what does that even mean?". Think about it like a more traditional thread pool. You want to run a function asynchronously, you spawn a new thread to go run that function and then optionally process the result when it's finished. Pekko adds a layer of abstraction to this so you can say "Hey Pekko, here's my function I want you to go run, go do it and get back to me when you're finished." You don't have to set up the thread yourself, manage the thread's lifecycle, worry about using a volatile variable or mutex to write results back safely to the main thread, or any of that dirty business. Pekko just does it all for you.

Play has a mechanism called an `Execution Context`. Essentially what this boils down to is that each execution context has its own thread pool that Pekko manages. When you use Java's asynchronous functions to run in a particular execution context, Pekko handles getting a thread from that thread pool, running the code on a thread in that pool, and fetching and returning the result.

Play has a `ClassLoaderExecutionContext` by default. But you can also create your own custom execution contexts, [which we do in CiviForm](https://github.com/civiform/civiform/blob/main/server/app/repository/DatabaseExecutionContext.java).
* `ClassLoaderExecutionContext` - What we use to run most things asynchronously
* `DatabaseExecutionContext` - Used by repository functions for making database queries
* `DurableJobExecutionContext` - Used by [Durable Jobs](#Durable-Jobs) for executing in the background
* `ApiBridgeExecutionContext` - For executing API Bridge functions (coming soon)

