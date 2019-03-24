![alt text](https://github.com/wfragoso02/NextUp/blob/master/app/assets/images/7eafeab6-7e83-4b28-844e-ec51cb2c46b9.png)
# Backend Routes

# HTML
* `GET` `StaticPagesController#root`

# API Endpoints

## `Users`
* `POST /api/users`-create a user(signing up)
* `GET /api/users/` -signing in
* `PATCH /api/users/:id` - edit the users information (If admin)
## `Session`
* `POST api/session` -signing in
* `DELETE api/session` -signing out
## `Profiles`
* `GET /api/profiles` - see all the profiles
* `GET /api/profiles/:id` - see one profile (go to the genres index page)
* `POST /api/profiles` - create a profile
* `PATCH /api/profiles/:id` - edit a profile 
* `DELETE /api/profiles/:id` - delete a profile
## `Genres`
* `GET /api/genres` - see all the genres (the Home page)
* `GET /api/genres/:id` - see all the movies in a specific genre
## `Videos`
* `GET /api/videos/:id` -  see the video show page