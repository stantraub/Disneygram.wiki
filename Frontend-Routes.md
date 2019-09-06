# Frontend Routes

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * If user is logged in, will show Photo Feed
    * `PostIndex`
       * `PostIndexItem`
  * If logged out, will show Sign Up/Login Form
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `PostIndex`
    * `PostIndexItem`
* `/users/:userId`
  * `UserProfile`
  * `UserProfileIndex`
    * `UserProfileIndexItem`
* `/post/new`
  * `PostForm`
* `/posts/:postId`
  * `PostShow`
* `/posts/:postId/edit`
  * `PostForm`