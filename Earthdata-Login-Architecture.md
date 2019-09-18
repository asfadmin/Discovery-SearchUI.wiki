# Vertex Earthdata Login

Docs for URS can be found [here](https://wiki.earthdata.nasa.gov/display/URSFOUR/Working+With+The+Earthdata+Login+API). Here is a  what the js might look like on the client side:
 
## Flowchart

![Vertex earthdata login flowchart](https://github.com/asfadmin/SearchUI/blob/devel/wiki/login-flowchart.png)

```
const url = 'https://urs.earthdata.nasa.gov/oauth/authorize' +
  '?client_id=BO_n7nTIlMljdvU6kRRB3g&response_type=code' +
  '&redirect_uri=${ auth_api_url }' + // Redirect to auth api when done
  '&state=${vertex_url}/login_finished'; // Redirect back to application

const loginWindow = window.open(
  url,
  'Vertex: URS Earth Data Authorization',
  'scrollbars=yes, width=600, height= 600'
);

/* ...Grable the datapool cookie from the window if it isn't already set */
```

## Login Process using asf-urs api

1. Vertex opens a new window with the oauth/authorize url. where the redirect_uri query param is asf-urs url and the state query param is vertex's url
2. After the user enters valid creds URS redirects to asf-urs passing along the state param
3. asf-urs gets the token and sets the cookies
4. redirects the window back to vertex (from the state query param)

The url of the child login window can be check from the root when and when It gets redirected back to vertex the user will be logged in and the login window can be closed.
