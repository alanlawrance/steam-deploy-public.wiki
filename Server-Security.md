Once you deploy this application you may want to protect the endpoint from not authorized accesses, this can be done activating the HMAC-SH256 Signature verification step.

Unity Cloud Build will sign the post request that will send to you, then when you read it you'll be checking if the signature match yours, if so the request is valid. The signature verification is done by using a secret you will set on both your server and the Unity Cloud Build.

How to activate:
1. Generate a long and secure key
2. On Unity Cloud Build in the integration page set the key you have generated in the "Authorization Secret" and select "HMAC-SH256 Signature" in the dropdown below.
3. On the server rename the file "example.env" to ".env" and inside change from "test" to your generated key.
4. Restart the app and you are good to go.

