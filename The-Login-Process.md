The graphic below can help you to understand how our Login process via the Maks website works.

The code for our website is up on a [separate repository](https://github.com/adityashukzy/maks-website). As of now, the website is not hosted. To explore the website and try the login process on your local machine, you will need to follow the below steps.

## Setting up the Maks website
* Clone the maks-website repository.
```
git clone https://github.com/adityashukzy/maks-website.git
```

* Open the directory structure in your preferred editor. Start a new terminal.

* Install the npm modules.
```
npm i
```

* Start the server and run the app in development mode.
```
npm run dev
```

## Registering for an account
* Click on the Register for an account button on the bottom-right of the card.
![Screen Shot 2021-05-13 at 13 54 45](https://user-images.githubusercontent.com/20011207/118099395-cb590b00-b3f2-11eb-8fc6-4bc2f9059f73.png)

* Give a valid email address and a minimum 8-digit password.
![Screen Shot 2021-05-13 at 13 55 47](https://user-images.githubusercontent.com/20011207/118099486-edeb2400-b3f2-11eb-9b5d-5b118d1010c6.png)

## Logging into your account
* Enter your email address and password.
![Screen Shot 2021-05-13 at 13 57 04](https://user-images.githubusercontent.com/20011207/118099623-1b37d200-b3f3-11eb-850e-e00ca222eccd.png)

* Explore your dashboard. The dashboard below is for an old account hence there is already some data on violators. This is to give an idea of what the dashboard usually looks like.
![Screen Shot 2021-05-13 at 13 58 43](https://user-images.githubusercontent.com/20011207/118099777-563a0580-b3f3-11eb-9833-96cf4b16d18e.png)

## Setting up the software on your local machine
Now you just need to follow the login steps given in the README of this repository. In short, you can log in via the login_app.py script, and begin using the software using the maks_app.py script.

Any violators caught will then be visible in your dashboard.