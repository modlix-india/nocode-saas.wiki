# Introduction

We have implemented caching in the platform to provide the ability to cache the data and the resources used in the application. It helps in reducing the load on the server and trip to database, provides a faster response to the user. We are relying on multi layer caching, the first layer is the in-memory cache called Caffeine and the second layer is the Redis cache.

To disable the cache we can set the `spring.cache.type` to `none` in the configuration file.

We are not using the default cache manager provided by Spring and any of the annotations to cache the data here. One of the primary reasons is to manage the cache based on the client, application and other factors like user. The other reason is to integrate the Redis into this cache layer. To achieve this we use the ```CacheService```. The methods in this service will provide the ability to cache in the way we need.

```mermaid
sequenceDiagram
    AnyService->>+CacheService: Get data from cache with [key]
    alt is available
        CacheService->>+Caffeine: Get data with [key]
        Caffeine-->>-CacheService: Data    
    else not available
        CacheService->>+Caffeine: Get data with [key]
        Caffeine-->>-CacheService: null
        CacheService->>+Redis: Get data with [key]
        Redis-->>-CacheService: Data
    end
    CacheService-->>-AnyService: Data
```