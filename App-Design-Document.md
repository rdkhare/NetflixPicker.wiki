## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
The objective of NetflixPicker is to search Netflix movies by entering an actor or director. To add more fun to the app, the user will be taken to a screen after searching with a wheel containing all of the movies. The user will then be able to spin this wheel and whichever movie it lands on, a screen will pop up showing information about that movie.
#### Audience
Movie lovers! Anyone that is looking for new movies or any certain movies by a director or actor.
#### Experience
The user will interact with the app by entering in an actor or director in a UITextField. The user will then search and spin a wheel containing all of the movies and information will be revealed on the movie that is selected after spinning.
[Back to top ^](#)

---

### Technical

#### Screens
* Main Screen - Search for actor/director netflix movies.
* Spin Screen - Spin a wheel containing all of the movies by that actor/director you searched for.
* Information Screen - information displayed about the movie that the spinning has landed on.

#### External services
* NetflixRoulette API

#### Views, View Controllers, and other Classes
* Views
  * The main screen, spin screen, and information screen.
* View Controllers
  * Main View Controller, Spin View Controller, and Info View Controller.
* Other Classes
  * ViewController.swift - Main Screen
  * WheelViewController.swift - Spin Screen
  * InfoViewController.swift - Information Screen

#### Data models
* n/a

[Back to top ^](#)

---

### MVP Milestones
Get a spin wheel showing all movies searched for working with a basic UI showing the movie's information that is landed upon.

#### Week 1
_planing your app_
* Finish the basic UI of the app - 0.5 day
* Get the JSON from the API - 1 day
* Pass information from first screen to second - 1 day
* Make the spin wheel - 1 day
* Display the information of the movie landed upon - 0.5 day

[Back to top ^](#)