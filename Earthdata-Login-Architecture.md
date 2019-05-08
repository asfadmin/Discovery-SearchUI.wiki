# Vertex Earthdata Login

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

![Vertex earthdata login flowchart](https://github.com/asfadmin/SearchUI/blob/devel/wiki/login-flowchart.png)