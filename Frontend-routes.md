## Frontend Routes

Our components are organized as follows:
* Root
   * App
      * Navbar 
      * (main component goes here)
      * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `#/`
  * Splash
* `#/login`
  * SessionForm
* `#/signup`
  * SessionForm
* `#/dashboard`
* `#/user/:userId`
  * UserShow
* `#/teachers/:language`
  * TeachersIndex
* `/:teacherId/:language`
  * TeacherShow