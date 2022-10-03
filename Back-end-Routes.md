# **Backend Routes**


## **HTML**

* GET `/ - StaticPagesController#root`

## **API Endpoints**

### **users**
* GET `/api/users` - Returns User information of tracks and comments for search feature.
* POST `/api/users` - User Sign Up
* SHOW `/api/users/id` - Returns User page

### **session** 
* POST `/api/session` - User Login
* DELETE `/api/session` - User Logout

### **tracks** 
* GET `/api/users/tracks` - Returns Track information for search feature
* GET `/api/users/tracks/:id` - Returns specific Track
* POST `/api/tracks` - Create a Track
* PATCH `/api/tracks/:id` - Edit a Track
* DELETE `/api/tracks/:id` - Delete a Track

### **comments**
* POST `/api/users/tracks/comments` - Create a Comment on a Track
* PATCH `/api/users/tracks/comments/:id` - Edit a Comment
* DELETE `/api/users/tracks/comments/:id` - Delete a Comment

### **likes**
* POST `/api/users/tracks/likes` - Like a Track
* DELETE `/api/users/tracks/likes/:id` - Unlike a Track

