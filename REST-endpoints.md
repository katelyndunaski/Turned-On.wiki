### Create a new user account.

.ajax({

    type:"POST",

    data:{"userPhoneNumber":"2063838296", "firstName":"Adam", "regionCode":"SCA"},

    url: "http://www.yosephradding.com:8000/create",

    success: //Your success function,

    ...

};

-> returns HTTP status code 200 (success).

### Generate an SMS to the user that contains a verification code.

.ajax({

    type:"POST",

    data:{"userPhoneNumberToVerify":"2063838296"},

    url: "http://www.yosephradding.com:8000/sendSmsVerificationCode",

    success: //Your success function,

    ...

};

-> returns HTTP status code 200 (success).

### Check whether an SMS code is valid for a user, and returns a new token for all future interactions.
.ajax({

    type:"POST",

    data:{"number":forPhoneNumber,"verificationCode":1234},

    url: "http://www.yosephradding.com:8000/checkWhetherSmsVerificationCodeIsValidAndReturnAToken",

    success: //Your success function,

    ...

};

-> returns HTTP status code 200 (success) and JSON object in the body of the response: {"authToken":123456789}

-> or if the code doesn't match, it returns HTTP status code 401.

### Gets user info (name, location, groups with on/off status) for a user. Requires token for auth.

.ajax({

    type:"POST",

    data:{"number":forPhoneNumber,"securityToken":123456789},

    url: "http://www.yosephradding.com:8000/getUserInfo",

    success: //Your success function,

    ...

};

-> returns HTTP status code 200 (success) and JSON object in the body of the response: {"groupsWithStatus": [], "firstName": "Adam", "location": "SCA"}

-> or if the token has expired, it returns HTTP status code 401.

### Subscribes a user to a group. They will be "turned on" by default.

.ajax({

    type:"POST",

    data:{"userPhoneNumber":"2063838296", "groupName":"dogs", "securityToken":123456789},

    url: "http://www.yosephradding.com:8000/subscribeUserToGroup",

    success: //Your success function,

    ...

};

-> returns HTTP status code 200 (success).

### Get all Locations choices

do a get request to this URL http://yosephradding.com:8000/giveMeRegions/

->returns HTTP status code 200 (success) and an array of JS objects wiht code and Name. 

Example:

[{"code": "PRI", "name": "Providence, RI"}, {"code": "NNY", "name": "New York, NY"}, {"code": "SCA", "name": "San Francisco, CA"}, {"code": "ELM", "name": "East Lansing, MI"}] 