![alt text](https://github.com/wfragoso02/NextUp/blob/master/app/assets/images/logo1.png)
# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`
---

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * Splash
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/home`
  * ProfileComponent
  * ProfileContainer
* `/profiles/:profileId`
  * GenreIndex
    * VideoIndexItem
* `/genres/:genreId`
  * GenreComponent
    * VideoIndexItem
* `/videos/:videoId`
  * VideoShow
* `/search`
  * SearchComponent
    * VideoIndexItem
  * SearchContainer
* `/profiles/:profileId/edit`
  * ProfileForm
