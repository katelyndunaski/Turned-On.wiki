### Generate an SMS to the user that contains a verification code.

http://testbrown.azurewebsites.net/sendSmsVerificationCode/2063838296

-> returns HTTP status code 200 (success).

### Check whether an SMS code is valid for a user, and returns a new token for all future interactions.

http://testbrown.azurewebsites.net/checkWhetherSmsVerificationCodeIsValidAndReturnAToken/forPhoneNumber/2063838296/withCode/1234

-> returns HTTP status code 200 (success) and JSON object in the body of the response: {"authToken":123456789}

-> or if the code doesn't match, it returns HTTP status code 401.

### Gets user info (name, location, groups with on/off status) for a user. Requires token for auth.

http://testbrown.azurewebsites.net/getUserInfo/forPhoneNumber/2063838296/withToken/123456789

-> returns HTTP status code 200 (success) and JSON object in the body of the response: {"firstName":"Adam", {"dogs":"on", "cats":"off", "dolphins":"on"}, "location":"San Francisco, CA"}

-> or if the token has expired, it returns HTTP status code 401.