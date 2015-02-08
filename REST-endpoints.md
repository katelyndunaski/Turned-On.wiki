http://testbrown.azurewebsites.net/sendSmsVerificationCode/2063838296

-> returns HTTP status code 200 (success).

http://testbrown.azurewebsites.net/checkWhetherSmsVerificationCodeIsValidAndReturnAToken/forPhoneNumber/2063838296/withCode/123456789

-> returns HTTP status code 200 (success) and JSON object in the body of the response: {"authToken":123456789}

-> or if the code doesn't match, it returns HTTP status code 401.