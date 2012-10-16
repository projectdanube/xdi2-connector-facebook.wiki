Various sequences in the interaction between a user, XDI client, XDI2 server and the Facebook Graph API.

## Sequence 1

This diagram shows how a user can authorize an XDI2 Server to access a Facebook account. This involves a standard OAuth 2.0 redirection sequence ([Authorization Code Grant](http://developers.facebook.com/docs/authentication/server-side/)) to obtain an access token, which is then stored in the user's XDI graph for later use.

![websequencediagrams-obtaining-facebook-oauth-access-token.png](https://raw.github.com/peacekeeper/xdi2-connector-facebook/master/resources/websequencediagrams-obtaining-facebook-oauth-access-token.png)

Source: [websequencediagrams-obtaining-facebook-oauth-access-token.txt](https://raw.github.com/peacekeeper/xdi2-connector-facebook/master/resources/websequencediagrams-obtaining-facebook-oauth-access-token.txt)

### Example XDI $add message

This is an example XDI $add message that can be used to store an OAuth access token in a user's XDI graph:

	=!1111$($msg)$(!1)/$is()/(=!1111)
	=!1111$($msg)$(!1)/$do/$do
	=!1111$($msg)$(!1)$secret$!($token)/!/(data:,s3cret)
	=!1111$($msg)$(!1)$do/$add/(+(https://facebook.com/)=!1111$oauth$!(+token)/!/(data:,<oauth-access-token-here>))

## Sequence 2

This diagram shows what happens when an XDI client makes a request to a part of the user's graph that maps to personal data in a Facebook account. For this to work, the OAuth 2.0 access token is needed, i.e. Sequence 1 must have been completed first.

![websequencediagrams-xdi-get-request-handled-by-facebookcontributor.png](https://raw.github.com/peacekeeper/xdi2-connector-facebook/master/resources/websequencediagrams-xdi-get-request-handled-by-facebookcontributor.png)

Source: [websequencediagrams-xdi-get-request-handled-by-facebookcontributor.txt](https://raw.github.com/peacekeeper/xdi2-connector-facebook/master/resources/websequencediagrams-xdi-get-request-handled-by-facebookcontributor.txt)