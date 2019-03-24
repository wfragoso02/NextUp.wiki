![alt text](https://github.com/wfragoso02/NextUp/blob/master/app/assets/images/7eafeab6-7e83-4b28-844e-ec51cb2c46b9.png)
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
  * Home
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/profiles`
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
