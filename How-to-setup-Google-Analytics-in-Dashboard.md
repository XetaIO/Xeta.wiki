#### Requirements
:package: PHP cURL extension http://php.net/manual/fr/book.curl.php

#### Create your Google Analytics Account

First you will need to setup your Google Analytics account. I asume you know how to do that and how to generate the code to insert in a HTML page. Now you have the code, you will change a configuration key in the file `config/xeta.php` :
![Analytics Tracker](https://cloud.githubusercontent.com/assets/8210023/4535894/b56c8bda-4dbc-11e4-93ad-e7e5e1fe167f.png)
You just need to set your code tracker, the code to insert in a HTML page is **already setup** (In `src/Template/Element/google-analytics.ctp`)

#### Configure your Google Analytics API
Now we will setup the Google Analytics API, this setup will **take a little time**, please follow **strictly** the steps below :
* Create a [Google Project](https://console.developers.google.com/project). The page look like this :
![pqgkzra](https://cloud.githubusercontent.com/assets/8210023/4535637/ba9d475c-4db7-11e4-8ec7-67db9ea49703.png)
* Enable the Google Analytics API service in `APIs & auth` => `APIs` :
![Enable the Google Analytics API service](https://cloud.githubusercontent.com/assets/8210023/4535659/0a5eba28-4db8-11e4-8fa6-1fbccf8b460e.png)
* `Create new Client ID` with **OAuth** and choose `Service account` :
![Create new Client ID](https://cloud.githubusercontent.com/assets/8210023/4535675/948fd8e4-4db8-11e4-94d7-a97a8c2b6c3a.png)
* Now you will setup the file `config/app.php` :
``` php
'Analytics' => [
	'enabled' => false
	'start_date' => '',
	'client_id' => '',
	'profile_id' => '',
	'private_key' => ''
]
```
* Keys configuration :
    * `'enabled' => true`
    * `'start_date' => '2014-08-01'` (For exemple)
    * `'client_id' => 150859763316-ml1ur664lsu2q4k4rpv7r1fc2bedi7pe@developer.gserviceaccount.com` (For Exemple)
    The `client_id` must be an email and look like this `xxxxxxxxxxx@developer.gserviceaccount.com`. You will found this email when you have Created your new Client ID :
![client_id](https://cloud.githubusercontent.com/assets/8210023/4536086/cf6f4d4e-4dbf-11e4-9284-59f0f8de63b7.png)
    * `'profile_id' => 'ga:58288350'` (For exemple) You will found this ID, in your Google Analytics Account : `Admin` => `View column` => `View Settings` : **Don't forget to add `ga:` before the ID**
![View Settings](https://cloud.githubusercontent.com/assets/8210023/4535810/09e592da-4dbb-11e4-87bd-fc9d73509047.png) and `View ID` :
![View ID](https://cloud.githubusercontent.com/assets/8210023/4535829/8fcba9c0-4dbb-11e4-90ee-4c9236c8a583.png)
    * `'private_key' => __DIR__ . '/analytics-certificate.p12'` Now you will download a certificate file with a `.p12` extension and rename this file in `analytics-certificate.p12` and put this file into `config/analytics-certificate.p12` like this :
![analytics-certificate](https://cloud.githubusercontent.com/assets/8210023/4535860/1d19b074-4dbc-11e4-973e-9b2198c15abe.png) The certificate can be download here : 
![download certificated](https://cloud.githubusercontent.com/assets/8210023/4535867/46db9904-4dbc-11e4-84a1-0beee7dcfaaa.png)
* Set the authorization in your Google Analytics : `Admin` => `Property` => `Manage Users` 
![screenshot_19](https://cloud.githubusercontent.com/assets/8210023/4536201/03d496e6-4dc2-11e4-8962-3d6c80ba2a10.png)
Change to `Collaborate and Read & Analyze` :
![screenshot_20](https://cloud.githubusercontent.com/assets/8210023/4536198/fa9cfde8-4dc1-11e4-9ba0-94c5a8467f4b.png)

Congralutation, you have setup your first Google Analytics API ! :sweat_smile:


#### Some errors that occurred when i installed my Analytics API
* **Curl error (60): SSL Certificate problem: Unable to get local issuer certificate**

This error means that the cURL extension is not properly configured. Go to http://curl.haxx.se/docs/caextract.html and download the file `cacert.pem`. Put this file where you want, but idealy, i have placed this file into `C:\Program Files (x86)\Wamp\bin\php\php5.5.12\cacert.pem`. When you have done this, open your **php.ini** and search `curl.cainfo` and uncomment the line by removing the `#` and setup like this `curl.cainfo = "C:\Program Files (x86)\Wamp\bin\php\php5.5.12\cacert.pem"`, save and restart your server.

If you had some error and you successfully resolved your error, please contact me and i will add your error in this list to help people. :smile: 