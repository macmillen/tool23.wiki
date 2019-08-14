# Introduction

Tool23 is an application to lend your stuff you don't need every day or to borrow something you don't want to buy. This Documentation explains the crucial things to understand how it works.

### The Documentation can be found under the following URL:

[verleihapp.web.app](https://verleihapp.web.app/overview.html)

### Check out our showcase video as well!

[Showcase Video](https://verleihapp.web.app/showcase.mov)

### Install Tool23 for Android

[Download APK](https://verleihapp.web.app/tool23.apk)

### The presentation slides are accessible under the following URL:

[Presentation](https://docs.google.com/presentation/d/1qDEyD9wbnVm832pSo0lLxCw9gdSqLcSDYbCweCx-Qyc/edit?usp=sharing)

### Our Node.js Server API is hosted here:

[Server API](https://tool23.herokuapp.com)

### Key features

+ location-based list of items 
+ search function to find specific items in the neighborhood
+ transactions: everything from the request to the completed rental is saved as a transaction
+ review system of transactions

### How does it work?

The app works location-based. Every user has its geodata saved in the database, so we can calculate the distance between the user and an item uploaded by a different user.



### Stack

+ Frontend: 
  + Ionic v4
  + Angular 8
+ Backend: 
  + NodeJS
  + Firebase for authentication 
  + MongoDB as database
