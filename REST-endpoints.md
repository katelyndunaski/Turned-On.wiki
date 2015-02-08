### Generate an SMS to the user that contains a verification code.

http://www.yosephradding.com:8000/sendSmsVerificationCode/2063838296

-> returns HTTP status code 200 (success).

### Check whether an SMS code is valid for a user, and returns a new token for all future interactions.

http://www.yosephradding.com:8000/checkWhetherSmsVerificationCodeIsValidAndReturnAToken/forPhoneNumber/2063838296/withCode/1234

-> returns HTTP status code 200 (success) and JSON object in the body of the response: {"authToken":123456789}

-> or if the code doesn't match, it returns HTTP status code 401.

### Gets user info (name, location, groups with on/off status) for a user. Requires token for auth.

http://www.yosephradding.com:8000/getUserInfo/forPhoneNumber/2063838296/withToken/123456789

-> returns HTTP status code 200 (success) and JSON object in the body of the response: {"firstName":"Adam", {"dogs":"on", "cats":"off", "dolphins":"on"}, "location":"San Francisco, CA"}

-> or if the token has expired, it returns HTTP status code 401.

### Subscribes a user to a group. They will be "turned on" by default.

http://www.yosephradding.com:8000/subscribeUserToGroup/forPhoneNumber/2063838296/toGroup/cats/inRegion/SFC/withToken/123456789

-> returns HTTP status code 200 (success).

-> or if the token has expired, it returns HTTP status code 401.

