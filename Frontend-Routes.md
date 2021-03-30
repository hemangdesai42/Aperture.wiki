User-Facing Routes

## /login

Log-in Page

This page displays a log-in form:

     * GET   /login
     
     * POST  /login

## /signup

Sign-Up Page

This page displays a registration form:

     * GET   /signup
    
     * POST  /signup

## /
This page displays the main page that contains a navbar with login, signup, and home button with a welcome to Aperture message. Eventually a search bar will be added in the navbar as well.

     * GET   /
 
## /home/users/:id

Home Page

This page is where a user lands after logging in or signing up which contains a navbar at 
   the top that persists on each page with a logo as the home button, a logout button, and profile icon that 
   is also a button that redirects to the profile page of the user. On the homepage there will be a grid 
   layout of images that can be hovered over to reveal information such as artist name, and can be clicked on 
   to be directed to that photo page. On the right side there will be a sidebar with user photos in the first

     * GET   /home/users/:id

## /home/users/:id/profile

User Profile Page

When a user click on their profile icon in the navbar they are directed to their profile page which will consist of their information (username, email), list of photos, and albums. Eventually this page will include liked photos, and a count for followers and following.

     * GET   home/users/:id/profile

## /photos/:id

Individual Photos Page

This page is where the specific photos are displayed which will include a persisting navbar, followed by the image in the center. Below the image will have the author's name, a follow button if not following and if following the button is not longer there it displays following. Below the information will have the like button as well as number of likes, and comments by other users. For a registered user they can create, edit, or delete a comment. The comment will include the user's name, their icon, and their message. Also before the comments there will be a list of tags associated with the images. (Likes/Followers/Following are bonus features)


     * GET        /photos/:id
     * POST       /photos/:id
     * DELETE     /photos/:id
     * POST       /photos/:id/comments
     * PUT/PATCH  /photos/:id/comments/:id
     * DELETE     /photos/:id/comments/:id
     * POST       /photos/:id/likes
     * PUT/PATCH  /photos/:id/likes/:id
     * DELETE     /photos/:id/likes/:id

## /albums/:id

Album Pages

When a user clicks on an album whether from the homepage or their profile page they are taken to a page that displays all of the images in the album that can be clicked on and will enlarge the image and have information about the image. Eventually add the ability to upload and edit new albums bu user.

     * GET        /albums/:id
     
     