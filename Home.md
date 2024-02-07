# Introduction

![O](images/logo.svg)penbracket is a no-code/low-code platform for creating SaaS applications using various resources from the marketplace. These resources from the marketplace help in creating a SaaS application without writing a single line of code. The resources are created by the community from with in our organization.

> [!IMPORTANT]
> The nocode-ui repository is a part of the platform and contains the code for the UI application. It is a React application used to create the UI for SaaS applications built on this platform.

## Components of the platform - Backend

- **Security**: Security is a crucial component of this platform, providing secure data isolation for different tenants and safeguarding the application from potential attacks.
- **CORE**: Core is the heart of the platform, provides various features like functions, storage, triggers, event actions, and many more.
- **UI Backend**: UI backend provides the every changing definitions of the applications and the resources used in the application. It serves the UI application which is part of the nocode-ui repository.
- **Files**: Files is a storage service that provides the ability to store and retrieve files from the platform. It has the capability to store static files used in the UI or secured files used for business. Both stored in the same place, but the authorization determines the read or write access to a file.
- **Scheduler**: Scheduler is a service that provides the ability to schedule a function or event action to run at a specific time or at regular intervals. :bangbang: In future we use this scheduler to schedule events in the BPM engine to run an action or a step at a specific time or at regular intervals.

## Components of the platform - UI

- **UI**: The UI is a React application that is used to render the definitions served by the UI backend.
- **UI Components**: The UI components are the building blocks of the UI application. These components are used to create the pages.

## Other Aspects

- **Caching**: Caching is a crucial part of the platform, it provides the ability to cache the data and the resources used in the application. It helps in reducing the load on the server and provides a faster response to the user. We are relying on multi layer caching, the first layer is the in-memory cache called Caffeine and the second layer is the Redis cache.

- **DevOps**: DevOps is a crucial part of the platform, it provides the ability to deploy the application and the resources used in the application. It helps in reducing the load on the server and provides a faster response to the user. We are relying on multi layer caching, the first layer is the in-memory cache called Caffeine and the second layer is the Redis cache.

## :bangbang: Future
