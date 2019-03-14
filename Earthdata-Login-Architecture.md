# Vertex Earthdata Login

Earthdata login will be handled through the legacy vertex application. The only modification will be allowing for 
the client (new ui) to provide it's own callback url. The callback url will be passed through using the state param on the [/oauth/authorize](https://developer.earthdata.nasa.gov/urs/urs-integration/working-with-the-earthdata-login-api/api-documentation#APIDocumentation-oauth-authorize) endpoint.

The only backend change should just be to read the applications redirect url from the state passthrough param that earthdata provides
 
Change [this](https://github.com/asfadmin/vertex/blob/faba5702b8963bb0a9ac9d7c7008df0e91557c6a/URSA2-perl-module/lib/URSA2/Controller/services.pm#L217)

```
my $redir = $r->{'redirect'};
```
to this

```
my $redir = $r->{'state'};
```
More modifications might be necessary with passing the cookie along to the dynamic redirect url but it looks like the code for doing the redirect is [already in place](https://github.com/asfadmin/vertex/blob/faba5702b8963bb0a9ac9d7c7008df0e91557c6a/URSA2-perl-module/lib/URSA2/Controller/services.pm#L342-L349), it's
just using a param that isn't supported by Earthdata.

Then when opening the login window pass login finished page as the state query param. 

### Example

Here is a rough estimate of what the js will look like on the client side:
 
```
    const url = 'https://urs.earthdata.nasa.gov/oauth/authorize' +
      '?client_id=BO_n7nTIlMljdvU6kRRB3g&response_type=code' +
      '&redirect_uri=https://vertex.daac.asf.alaska.edu/services/urs4_token_request' +
      '&state=${vertex_url}/login_finished';

    const loginWindow = window.open(
      url,
      'Vertex: URS Earth Data Authorization',
      'scrollbars=yes, width=600, height= 600'
    );

    /* ...Grable the datapool cookie from the window if it isn't already set */
```
 
## Flowchart
This is a flowchart of the whole processes. The access_token will just be the datapool cookie in this situation.

![Vertex earthdata login flowchart](https://raw.githubusercontent.com/asfadmin/SearchUI/devel/wiki/login-flowchart.png?token=AYHcj3DizV1ZpGmZbeIi7dgr_CdgU12Vks5ck-lpwA%3D%3D)