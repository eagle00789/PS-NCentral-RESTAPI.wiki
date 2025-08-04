## `Connect-Ncentral`

### Synopsis
Connect to N-Central using the REST API.

### Description
This function connects to the REST API of N-Central.

### Parameters

| Name       | Description                                                             | Required |
|------------|-------------------------------------------------------------------------|----------|
| `JwtToken` | Defines the JWT Token used for authorization to the API.               | Yes      |
| `BaseUrl`  | Specifies the URL of the N-Central instance to connect to.             | Yes      |

### Example

```powershell
Connect-Ncentral -JwtToken as34789kjasndcv9813247891234asjkldv.qwuiop1237894jfvhqwiop2973 -BaseUrl ncentral.example.com
```

This will connect to the N-Central server hosted on `ncentral.example.com` using the provided access token.
