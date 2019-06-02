# Auth Endpoints

There is only 2 auth endpoints. Register and login.

## Login

#### Request

<table>
  <tr>
    <th>Endpoint</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/auth/Login</td>
    <td>POST</td>
    <td>Login with email and password</td>
  </tr>
</table>

#### Return

<table>
  <tr>
    <th>Status Code</th>
    <th>Return Data</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>200</td>
    <td>{ token: "JWT_TOKEN" }</td>
    <td>Successfully logged in and returned jwt token</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ errors: [Array] }</td>
    <td>Validation errors.</td>
  </tr>
  <tr>
    <td>401</td>
    <td>{ error: 'Invalid password' }</td>
    <td>Incorrect password</td>
  </tr>
  <tr>
    <td>404</td>
    <td>{ error: 'Account does not exists' }</td>
    <td>Check email or register account.</td>
  </tr>
</table>

----

## Register

#### Request

<table>
  <tr>
    <th>Endpoint</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/auth/login</td>
    <td>POST</td>
    <td>Register with email and password</td>
  </tr>
</table>

#### Return

<table>
  <tr>
    <th>Status Code</th>
    <th>Return Data</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>201</td>
    <td>{ token: "JWT_TOKEN" }</td>
    <td>Successfully registered account and returned jwt token</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Email already taken" }</td>
    <td>Email taken. Try logging in</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ errors: [Array] }</td>
    <td>Validation errors.</td>
  </tr>
</table>