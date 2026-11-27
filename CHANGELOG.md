## [2.5.0] 2026-11-27
* BREAKING: Flutter 3.47 updates
* Upgrade dependencies
* Android migrate to Gradle and AGP 9+

## [2.4.4] 2026-08-21
* Upgrade dependencies

## [2.4.3] 2026-06-21
* Fix: The current context is null, because there is no widget in the tree that matches this global key. Added mounted checks.

## [2.4.2] 2026-05-06
* Flutter 3.41 updates

## [2.4.1] 2026-03-18
* Fix "Null check operator used on a null value", caused due to _DelayRenderedWidgetState.didUpdateWidget calling set state in a Timer

## [2.4.0] 2026-02-07
* BREAKING: Flutter 3.38 updates
* BREAKING: Bump minimum supported Flutter version to 3.35
* Upgrade dependencies
* Upgrade example app to Gradle 8.14
* Upgrade example sourceCompatibility JavaVersion.VERSION_17, targetCompatibility JavaVersion.VERSION_17
* Upgrade example Kotlin to 2.2.21

## [2.3.4]

* Flutter 3.32 updates

## [2.3.3]

* Use MediaQuery.sizeOf instead of MediaQuery.of to avoid unnecessary rebuilds
* Flutter 3.24 updates
* Bump minimum supported sdk to 3.5

## [2.3.2]

* Add `closeOnBack` to close intro when back button or back gesture is performed, with this you 
  don't need to manually add a `WillPopScope` in your app.
* Fix: FlutterIntroException: The current context is null, because there is no widget in the tree that matches this global key.
* Bump minimum supported Flutter version to 3.3.0

## [2.3.1]

* Throw a friendly error when something goes wrong.

## [2.3.0]

* Add `useAdvancedTheme` in `StepWidgetBuilder`, you can customize the component style at will. 

## [2.2.1]

* Rename `onHighlightWidgetOnTap` to `onHighlightWidgetTap`.

## [2.2.0]

* Breaking update: move `maskClosable` to `Intro`.
* Add `onHighlightWidgetOnTap` in `Intro`.
* Add `currentStepIndex` in `IntroStatus`.
* Fix the bug that when `maskClosable` is true, clicking on the highlighted widget will also trigger the event,
  Now only click on the blank area of the mask will trigger the event.

## [2.1.1]

* Fix bug.

## [2.1.0]

* Add `getStatus` method to get current status, it's very useful in some cases.
* Remove the `currentStepIndex` property exposed by the intro instance, it's useless and has bugs.

## [2.0.2]

* Fix bug.

## [2.0.1]

* Fix bug.

## [2.0.0]

* Migrating to null safety.
* Replace deprecated components.

## [1.1.0]

* Add `maskClosable` property in `defaultTheme` to set click on whether the mask is allowed to be closed.

## [1.0.0]

* Breaking update: remove `btnLabel` and `showStepLabel`.
* Add `maskColor` to set mask color of step page.

## [0.8.0]

* Add `noAnimation` property to disable animation.

## [0.7.0]

* Refactor the `useDefaultTheme` method, deprecated `btnLabel` and `showStepLabel`, and use `buttonTextBuilder` instead.

## [0.6.0]

* Expose `currentStepIndex` on intro instance.
* Fix bug.


## [0.5.1]

* Fix bug.

## [0.5.0]

* Add `dispose` method to destroy the guide page.

## [0.4.1]

* Fix style issues that may occur in some cases.

## [0.4.0]

* Fix the problem that the prompt text will exceed the screen boundary.
* Added `setStepConfig` and `setStepsConfig` methods to set step settings.

## [0.3.4]

* Improve Readme & API.

## [0.3.3]

* Improve Readme.

## [0.3.2]

* Migration code repositories address.

## [0.3.1]

* Fix readme.

## [0.3.0]

* Homepage change.

## [0.2.0]

* Breaking update: `StepWidgetParams` refactor.
* Improved documentation.

## [0.1.0]

* Breaking update: The calling method has been changed, and now uses a more concise way.

## [0.0.4]

* Added padding property.

## [0.0.3]

* Optimize animation effects.

## [0.0.2]

* Add Readme.

## [0.0.1]

* First version.
