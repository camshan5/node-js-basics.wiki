## Handling Status Code Errors

### [Section 3 Video 3](https://teamtreehouse.com/library/handling-status-code-errors)

In this video we’ll handle HTTP errors.

**Documentation**
*  [http.STATUS_CODE](http://nodejs.org/api/http.html#http_http_status_codes) 

**STATUS_CODES**
The `STATUS_CODES` array is not on the https object. `STATUS_CODES` can be found on the http object. To include the `STATUS_CODES` use the following code:

```javascript 
const http = require(‘http’);

const http.STATUS_CODES;
```
