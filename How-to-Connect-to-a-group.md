## Connecting to another group
### 1. Login to admin
![admin login](https://raw.githubusercontent.com/kkwong02/CMPUT404-project/master/docs/images/admin_login.png)
### 2. Click on the "Add" link next to connected servers
![add server](https://github.com/kkwong02/CMPUT404-project/blob/master/docs/images/admin_1.png)

You should see this page:
![form](https://github.com/kkwong02/CMPUT404-project/blob/master/docs/images/admin_2.png)

### 3. Authenticating the other server
The first section of the form includes credentials for the other server to connect to you. The username and password are what you would give to the other server.
![their creentials](https://raw.githubusercontent.com/kkwong02/CMPUT404-project/master/docs/images/admin_3.png)

### 4. Server Information
The next section is the basic information of the server you are connecting to.
![](https://raw.githubusercontent.com/kkwong02/CMPUT404-project/master/docs/images/admin_4.png)
Both fields require a trailing slash.
The hostname is the base URL to their server.\
The prefix is the path to their API. This can be blank if their API is only the hostname. \
Ex. You want to connect to a server who has their API at `http://frandly-neigbour.herokuapp.com/api`.\
The hostname field should be `http://frandly-neighbout.herokuapp.com/`
The prefix field should be `api/`

### 5. Authenticating your server to the other server
Enter the authentication information given to you by the other server here.
![](https://raw.githubusercontent.com/kkwong02/CMPUT404-project/master/docs/images/admin_6.png)
Send user is the username given by the other server.
send password is the password given by the other server.

### 6. Activating the connection
![](https://github.com/kkwong02/CMPUT404-project/blob/master/docs/images/admin_7.png)

Check the active box to activate the connection. This allows you to get posts from the other server, and them to get posts from you. \

If you would like to stop sharing with them in the future, edit the connected server and uncheck this box.

