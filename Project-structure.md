# Project structure

This page will document how the project is structured to serve as a guide for any new contributors and documentation for the old ones

## Structure by physical files

## high level directory view

## Detailed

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
      * 