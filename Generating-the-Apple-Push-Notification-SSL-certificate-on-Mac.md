**Generating the Apple Push Notification SSL certificate on Mac:**

1.  Log in to the iPhone Developer Connection Portal and click App IDs
2.  Ensure you have created an App ID without a wildcard. Wildcard IDs cannot use the push notification service. For example, our iPhone application ID looks something like AB123346CD.com.serverdensity.iphone
3.  Click Configure next to your App ID and then click the button to generate a Push Notification certificate. A wizard will appear guiding you through the steps to generate a signing authority and then upload it to the portal, then download the newly generated certificate. This step is also covered in the Apple documentation.
4.  Import your aps_developer_identity.cer into your Keychain by double clicking the .cer file.
5.  Launch Keychain Assistant from your local Mac and from the login keychain, filter by the Certificates category. You will see an expandable option called “Apple Development Push Services”
6.  Expand this option then right click on “Apple Development Push Services” > Export “Apple Development Push Services ID123”. Save this as apns-dev-cert.p12 file somewhere you can access it.
7.  Do the same again for the “Private Key” that was revealed when you expanded “Apple Development Push Services” ensuring you save it as apns-dev-key.p12 file.
8.  These files now need to be converted to the PEM format by executing this command from the terminal:
```bash
openssl pkcs12 -clcerts -nokeys -out apns-dev-cert.pem -in apns-dev-cert.p12
openssl pkcs12 -nocerts -out apns-dev-key.pem -in apns-dev-key.p12
```
9.  If you wish to remove the passphrase, either do not set one when exporting/converting or execute:
```bash
openssl rsa -in apns-dev-key.pem -out apns-dev-key-noenc.pem
```
10. Finally, you need to combine the key and cert files into a apns-dev.pem file we will use when connecting to APNS:
```bash
cat apns-dev-cert.pem apns-dev-key-noenc.pem > apns-dev.pem
```

