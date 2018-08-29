### Section 2.2.1

##### 1) (For readers who know CSS) Create a new user, then use your browser’s HTML inspector to determine the CSS id for the text “User was successfully created.” What happens when you refresh your browser?

`notice`. The message disappears

##### 2) What happens if you try to create a user with a name but no email address?

I can usually.

##### 3) What happens if you try create a user with an invalid email address, like “@example.com”?

Nothing wrong happens, there is no validation, the user is created.

##### 4) Destroy each of the users created in the previous exercises. Does Rails display a message by default when a user is destroyed?

Yeah, the following message: `User was successfully destroyed.`

### Section 2.2.2

##### 1) By referring to Figure 2.11, write out the analogous steps for visiting the URL /users/1/edit.


1) The browser issues a request for the /users/1/edit URL.
2) Rails routes /users/1/edit to the edit action in the Users controller.
3) The before_action method asks the User model to retrieve a user with the id on params (User.find).
4) The User model retrieves the user with id equal to 1 from the database.
5) The User model returns the user with id equal to 1 to the controller.
6) The controller captures the user in the @user variable, which is passed to the index view.
7) The view uses embedded Ruby to render the page as HTML.
8) The controller passes the HTML back to the browser.3

##### 2) Find the line in the scaffolding code that retrieves the user from the database in the previous exercise.

```
@user = User.find(params[:id])
```

##### 3) What is the name of the view file for the user edit page?

`edit.html.erb`
