# How we structure the folders

The project is split into two main parts: **server** and **src**. The **src** folder holds the client application. The structure of the application is as followed: 
 + for every topic there is a folder
 + parts of this topic are in subfolders
 + example: **item** is the topic folder with **edit-item** and **item-detail** inside of it

# Folder structure

+ [server](https://git.thm.de/ema-ss19/verleih-app/tree/master/server)
  + [src](https://git.thm.de/ema-ss19/verleih-app/tree/master/server/src)
    + [config](https://git.thm.de/ema-ss19/verleih-app/tree/master/server/src/config)
    + [controllers]()
    + [middleware]()
    + [models]()
+ [src](https://git.thm.de/ema-ss19/verleih-app/tree/master/src)
  + [app](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app)
    + [footer](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/footer)
    + [guards](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/guards) ([Description](#guards))
    + [interceptors](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/interceptors) ([Description](#interceptors))
    + [item](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/item)
      + [edit-item](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/item/edit-item)
      + [item-detail](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/item/item-detail)
    + [main](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/main/main-list)
      + [search](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/main/main-list/search)
    + [models](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/models) ([Description](#models))
    + [services](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/services) ([Description](#services))
    + [transaction]()
      + [transaction-detail](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/transaction/transaction-detail)
      + [transaction-list](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/transaction/transaction-list)
    + [user](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/user)
      + [account-view](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/user/account-view)
        + [more](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/user/account-view/more) ([Description](#more))
      + [edit-user](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/user/edit-user)
      + [signup](https://git.thm.de/ema-ss19/verleih-app/tree/master/src/app/user/signup)

# Some special parts of the application

# guards
This folder contains our __auth.guard.ts__. This function checks if a user is authenticated. We use this to protect our application so that only authenticated users can use it.

# interceptors
The **token.interceptor.ts** sends a token with the user ID at every request to the server. In this way, the server can authenticate the user.

# models
Here we have all the models for our data. We use them as interfaces to create records like items or users to send the correct data structure to the server.

# services
Here you can find all the services we use in the application. Most are self-explaining. The FCM service is a Firebase service we use for push notifications. [Read more &rarr;](https://firebase.google.com/docs/cloud-messaging)

# more
Just a little helper view to let the user sign out.