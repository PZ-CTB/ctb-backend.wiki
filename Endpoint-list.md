### Authentication

* /register
  * Registration endpoint
  * ⭸ POST
    * email (string, required, format: email)
    * password (string, required, minLength: 8)
    * confirmPassword (string, required, minLength: 8)
  * ⮐ 201, message
* /login
  * Login endpoint
  * ⭸ POST
    * email (string, required, format: email)
    * password (string, required)
  * ⮐ 201, auth_token
* /me
  * User's information endpoint
  * ⭸ GET
  * ⮐ 200, uuid, email, wallet_usd, wallet_btc
* /logout
  * Logout endpoint
  * ⭸ POST
  * ⮐ 201, message
* /refresh
  * Token refresh endpoint
  * ⭸ POST
  * ⮐ 201, auth_token
* /change_password
  * User's password change endpoint
  * 🚧

### Stock market

* /chart
  * Chart data retrieval endpoint
  * 🚧
* /future_value
  * Model data estimation endpoint
  * 🚧