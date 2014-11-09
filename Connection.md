There are two way to connect to Hattrick and retrieve datas. It depends if you have your own user authentication or not.

If you don't have your own authentication you have to get a new OAuth token each time a user visit your site.
On other hand if you identify each user, you can store OAuth token to his profile, then you don't need to login again on Hattrick.

Connection is performed on 3 steps:

**First step: Retrieve a request token**

**Second step: Redirect to authorize page**

**Third step: Retrieve an access token**

```
// Include PHT file before starting session!
include 'PHT.php';
session_start();
/*
You must supply your chpp crendentials and a callback url.
User will be redirected to this url after login
You can add your own parameters to this url if you need,
they will be kept on user redirection
*/
try
{
 $HT = new CHPPConnection('consumerKey', 'consumerSecret', 'callbackUrl');
 // if you need some scope (rights) you have to set it as parameter
 $url = $HT->getAuthorizeUrl();
 // use this to be able to send lineup:
 // $url = $HT->getAuthorizeUrl('set_matchorder');
 // if you want several scopes, just add all as one string separated by commas:
 // $url = $HT->getAuthorizeUrl('set_matchorder,manage_challenges');
}
catch(HTError $e)
{
 echo $e->getMessage();
}
/*
Be sure to store $HT in session before redirect user
to Hattrick chpp login page 
*/
$_SESSION['HT'] = $HT;
/*
Redirect user to Hattrick for login
or put a link with this url on your site
*/
header('Location: '.$url);
```
You have two ways to make an authorization. Using above method `getAuthorizeUrl()` and another one called `getAuthenticateUrl()`. Here are the difference of both methods:

**Authorize:**

 - Token is always valid
 -User receives one htmail at each connection

**Authenticate:**

 - Token is valid for one hour
 - User receives only one htmail at the first connection

At this step, user is on Hattrick CHPP login page. He will be redirected to your callback url when his credentials are confirmed.
```
// In callback url page:
include 'PHT.php';
session_start();
$HT = $_SESSION['HT'];
/*
When user is redirected to your callback url
you will received two parameters in url
oauth_token and oauth_verifier
use both in next function:
*/
try
{
 $HT->retrieveAccessToken($_REQUEST['oauth_token'], $_REQUEST['oauth_verifier']);
 /*
 Now access is granted for your application
 You can save user token and token secret and/or request xml files
 */
 $userToken = $HT->getOauthToken();
 $userTokenSecret = $HT->getOauthTokenSecret();
 echo $HT->getClub()->getTeamName();
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```
If you have your own user authentication and saved user token on first login, you can request xml file without login user again (until user revoke access to your app)
```
// When you got a valid user token:
include 'PHT.php';
session_start();
try
{
 /*
 You don't need to login to Hattrick, you cas use
 user token (if you saved it) to retrieve xml
 Create PHT instance (no need to set a callback url)
 set user token and token secret, then request xml, it's easy :)
 */
 $HT = new CHPPConnection('consumerKey', 'consumerSecret');
 $HT->setOauthToken($userToken);
 $HT->setOauthTokenSecret($userTokenSecret);
 echo $HT->getClub()->getTeamName();
 /*
 You can save $HT to session and reuse it on others pages.
 Connection is persisted in PHT instance.
 */
}
catch(HTError $e)
{
 echo $e->getMessage();
}
```