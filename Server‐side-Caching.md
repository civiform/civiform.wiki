# Server-side Caching

## Overview

We use the play framework [Cache API](https://www.playframework.com/documentation/2.8.x/JavaCache) to cache expensive or frequent database calls that we make throughout the application.

Since there are sometimes multiple servers within CiviForm, we can't rely on clearing the cache, so we only cache data that won't change, such as obsolete or active versions of questions and programs (read more about the CiviForm version model [here](https://github.com/civiform/civiform/wiki/Data-versioning-model). We should never cache draft versions of anything, since those can be updated. 

## Adding a new cache

In order to add a new cache to CiviForm:
1. Ensure whatever is being cached won't change. Once set, we should only be "getting" values, not updating them.
2. Add the new cache to [application.conf](https://github.com/civiform/civiform/blob/df9b3515ec13cb23cc7bf1eefd4d445a8b69ebaa/server/conf/application.conf#L306)
3. Inject and use the cache in a class (example [here](https://github.com/civiform/civiform/blob/77bbba6e13405d743b1e9372b48d54cc57a444f8/server/app/repository/ProgramRepository.java#L70-L72)). Note: if there are potential risks, put the new cache behind a feature flag.

## Clearing the cache

If you need to clear the cache for some reason, this can be done by restarting server tasks in a production deployed version of the application, or through the additional dev tools in demo versions of CiviForm

## More information

You can read more about the background of caching in these documents:

- [Caching frequent db queries design](https://docs.google.com/document/d/1COr52i3ouS-hGcVL4SqoDLYDdrCwir3rGKbkjE3Tfgw/edit)
- [Program definition cache design](https://docs.google.com/document/d/1out9Sg5y7gVQISzB5212P1SJB8saT9XDYFoEVcAkvZk/edit)