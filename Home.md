Welcome to the habitica-ios wiki!

# Architecture

Right now, most of the app is written in ObjC under the MVC architecture ("Massive" View Controller). One of the long term goals is to migrate the app into a new architecture as well as porting it to swift.

Currently considering:
* MVVM (Model–view–viewmodel)

# Future breaking changes

## Restkit
RestKit has been a source of crashes and is one of the highest priorities to replace.

The alternatives considered are:
* [Alamofire](https://github.com/Alamofire/Alamofire#uploading)
  * Advantages
    * Allows for more custom implementations and a better amount of control
  * Disadvantages
    * Provides no structure
    * Allows request definitions to happen anywhere in the app instead of enforcing them inside a particular scope or class
* [Moya](https://github.com/Moya/Moya)
  * Advantages
    * Provides a structure
    * Has many plugins and extensions (supporting reactive programming as well as object mapping)
  * Disadvantages
    * Hard to be modular, most of the code will have to be stuck in a single class or have a lot more overhead when initially implementing the library