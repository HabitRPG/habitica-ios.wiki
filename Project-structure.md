# Project structure

This page will document how the project is structured to serve as a guide for any new contributors and documentation for the old ones

## Structure by physical files

### High level directory view

Those that have no description associated is because their names are self-explanatory

* Extensions
  * Various swift helpers used to reuse code
* UI
  * The start of the swift port, contains the view controllers (might be redundant with the view controllers folder)
* ViewController
  * Unused? Only `HRPGMaintenanceViewController` is inside, is it the about screen?
* Model
  * Contains some of the RestKit intermediate objects
    * Core Data
      * Contains the core data generated objects
* TableViewDataSources
  * A wrapper around the iOS `NSFetchedResultsController` and the TableViewDataSources, provides access to the objects in the local database (core data)
* TableViewController
  * The main app tables, has most of the viewcontrollers
* TableViewCells
* Views
  * The custom views
* TabBarController
* Collection view controllers
* Utilities
  * Can be considered the ObjC equivalent of the extensions folder.

### Detailed

* Extensions
  * LocalizedString
    * Provides an easier API to access localized strings such as: `"myString".localized`
  * Event-Extensions
    * Provides a way to ask Reactive what type of event it is
  * UIAlertController
    * Provides a pre-formatted UIAlertController
  * Signal-Extensions
    * Empty?
  * Designable-Extensions
    * Exposes the `cornerRadius` property to the storyboard (as a designable)
* UI
  * Purchases
    * SubscriptionViewController
      * Manages in-app-purchases
  * Intro
    * IntroViewController
      * The onboarding (the slideshow seen on first app launch)
  * Login
    * LoginTableViewController
      * The login view controller, is linked to the login view (via storyboards) and depends on the LoginViewModel in order to accomplish most of it's tasks. Partially ported to an MVVM architecture.
    * LoginViewModel
      * Part of the MVVM architecture, manages the underlying model behind the login screen


(to be continued)