![](https://github.com/kylebot0/Blok-tech/blob/master/public/img/logo.png)

# Project tech

The assignment is simply said, make a dating app.
In this wiki i will be explaining my research for my dating app along with the end result.

## FoodLove
Foodlove is a dating site for individuals who love food. Foodlove matches people based on their food and sexual preferences. You can change profiles, add photos, choose different types of food and above all, fun with people with the same food interests.

## Overview
0. Introduction
1. Analysis
2. Users
3. Job stories
4. Style guide
5. Requirements
6. Product
7. Local machine
8. Code of conduct

## Team members:
Kyle Bot (just me)


## Code of conduct
- Limit the subject line to 50 characters
- Capitalize the subject line
- Camelcasing a variable is a must
- Wrap the body at 72 characters
- Git commits require the method from Chris Bean (Add, Fix, Change)
- Master branch is protected, must require a pull request from a different branch
- Development branch is not protected and is used to work out features, bugs and fixes
- Merge requests require reviews.

#### ServerSide
We will be writing code according to the following standards:
```
ES6
PUG (templating)
MVC
```
#### Model
Model represents the shape of the data. Model objects main purpose is retrieving and storing data in a database. Data will be stored in an online database on MongoDB Atlas

My user model contains the following properties
```
_id: generated id stored as String,

food: [array with 1 or multiple strings],

firstName: String,

lastName: String,

email: String,

password: String hashed with Bcrypt,

gender: String,

age: Number,

image: String,

pref: String,

matchId: [array with 1 or multiple Strings]
```
#### View
The model will be passed onto the controller and the controller seeks out what data belongs in the view. The view engine is pug.

#### Controller
The controller handles all the data passed into it and tells where the data has to go.