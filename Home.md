Welcome to the habitica-ios wiki!

# Architecture

Right now, most of the app is written in ObjC under the MVC architecture ("Massive" View Controller). One of the long term goals is to migrate the app into a new architecture as well as porting it to swift.

Currently considering:
* MVVM (Model–view–viewmodel)

# Future breaking changes

## Restkit
RestKit has been a source of crashes and is one of the highest priorities to replace.

Currently testing the new networking layer at this [fork](https://github.com/migue1s/habitica-ios/tree/feature/networking)