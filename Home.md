#### [Home Page](https://csweb01.csueastbay.edu/~xp1699/Project1/home.html)

The main focus of the CSS on this website was communication and clarity. As such, there are a lot of containers dedicated to making the page elements stand out from the background and each other. For example, this is the CSS for the box containing the username and password fields on the account login page:
.container{
	background-color: #f2f2f2;
	padding: 20px;
	border-radius: 5px;
	box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    text-align: center;
}
Similar styling can be seen on numerous elements throughout the website.

The majority of the JavaScript used in this website is dedicated to account management. Accounts are stored in the sessionStorage, and are represented by associative arrays with keys for the username, password, address, and other details that are parsed into strings before being stored. Every account is stored under the key "accounts", and the account that is currently in use by the user is stored under the "currentAccount" key.