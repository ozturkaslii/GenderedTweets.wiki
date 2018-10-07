# How to use Twitter’s API

Firstly you will need a twitter account with your phone number attached for verification purposes. You will then need to go to apps.twitter.com and create app so we can reference the coresponding keys Twitter generates for this app. These are the keys that we will use with our application to communicate with the Twitter API.

Now going into the code, we will need to install python-twitter API library
`!pip install python-twitter`

Make sure you understand Twitters rules for using their API, if you do not follow their rules they can block you from accessing data. Here is a link to some of their rate limits https://dev.twitter.com/rest/public/rate-limiting

Now that we have our app, we have keys associated with the app.

Key Setup
* consumer_key — Find this in your app page under the “Keys and Access Tokens”
* consumer_secret — Right under consumer_key in the “Keys and Access Tokens” tab
* access_token_key — You will need to click the “generate tokens” button to get this
* access_token_secret — Also available after “generate tokens” is pressed

We will plug those specific keys into our function. Then we need to instantiate our class to be able to use our functions above:

`mine = twitterminer()`

