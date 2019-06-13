Frontend Routes
-----------------

The components are organized as follows:

-	Root
	- App
		- NavBar
		- (main component)
		- Footer
----------------------------

- ``` / ```
	- Landing
	- Login
	- Signup

- ``` / ``` <- current user logged in.
	- PhotoIndex [
		- PhotoIndexItem

- ```/photos/username```
	- Profile
	- Photos (PhotoIndex)
	- Albums (AlbumIndex)

- ```/albums``` or ```/photos/~/username/albums```
	- AlbumIndex

- ```/photos/~/username/photoId```
	- Photo
	- Favorite *bonus
	- Comments
		- Photo's Comments
	- Tags *bonus
	- Album
	- Photo edit
        - Photo delete
- ```/photos/~/upload``` or ```/home/upload```
	- Photo upload

- ```/username/new_album```
        - AlbumForm

- ```/albums/albumId```
        - AlbumShow


