# API Routes
***
* The **ToDoomList App** uses the following API routes to dynamically update the page to create a **single-page-app-like** feel for the user for specific features.
***
## User
***
* **Sign up:** Create a new account.
  + `POST /users` 

* **Login:** Lets a user login to an existing account.
  + `POST /session`

* **Logout:** Let's a user logout of their account.
  + `DELETE /session` 

* **Restore Session:** Keeps user logged in to their account.
  + `GET /session`
***
***
## Pictures
***
**C.R.U.D Operations:**

**CREATE:**
* Lets user upload new image, add to their account
  + `POST /pictures`

**READ:**
* Gets picture from db.
  + `GET /pictures/:pictureid`

**Update:**
* A user can rename/change description of picture
  + `PATCH /pictures/:pictureid`

**Delete:**
* A user can remove a picture from the db.
  + `DELETE /pictures/:pictureid`

***
## Albums
***
**C.R.U.D Operations:**

**CREATE:**
* Lets user create new album
  + `POST /albums`

**READ:**
* Gets album from db.
  + `GET /albums/:albumid`

**Update Album:**
* A user can rename/change description of album, change what pictures are in album + order.
  + `PATCH /albums/:albumid`

**Delete:**
* A user can remove an album from their account.
  + `DELETE /albums/:albumid`