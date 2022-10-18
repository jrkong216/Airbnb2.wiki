# Welcome to AirBnb2

### User Authentication:
New users can create an account with a username, email address and password. 
Submitting with invalid data, users will be informed about the invalidations.  
New users can log in as a demo user. 
Only the logged-in users can access create/edit spots and create/edit reviews.

### Feature 1 (Spots CRUD): 
Only if you are logged in can you create a spot. There are guard codes that don't allow the users to delete other user's spots. Only if you are the owner of the spot can you delete your own spot and update your spot information.

### Feature 2 (Spots CRD): 
Only if you are logged in can you review a spot. There are guard codes that don't allow users to delete other user's review. Only if you are the owner of the review can you delete your own review. A user cannot leave reviews on their own page. 