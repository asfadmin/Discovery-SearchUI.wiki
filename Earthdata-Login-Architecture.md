# Vertex Earthdata Login

Here is a  what the js might look like on the client side:
 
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
 
