# Innovaccer SMART on FHIR:

## Prerequisites:

- Simple 
- Should be as easy to use as the CERNER implementation
- Be as independent as possible from portal logic ( Sandbox is for FHIR, not portal )
- Use our client ID/Secret flow

## Proposed Flow:
- Create a github repo with our driver app ( DA )
- Have a file entrypoint.html in the DA, it would basically get api-url ( https://api-dev.oninnovaccer.com/fhir ), oauth-auth-url ( https://api-dev.oninnovaccer.com/fhiroauth/oauth/token ) and client-id ( client id ) values from url as query parameters
- Get people to fork it, deploy on github pages and give us the deployed app url
- People enter the URL in portal app, we hit it and check status.html if it exists etc ( can store metadata from here.
We make the button green in the portal if step 4 runs proper and the user can click the button to ‘launch’ the app.
- On launch we hit entrypoint.html in the DA with api-url ( https://api-dev.oninnovaccer.com/fhir ), oauth-auth-url ( https://api-dev.oninnovaccer.com/fhiroauth/oauth/token ) and client-id ( client id ) values as query parameters
- Ideal case but not possible, ( verification of client ID in entrypoint itself > ) [ Not supported in Kong, can be done with our portal db however ]
- possibility to store client_secret in something like Gitlab CI variables so that no need to enter secret 
- It stores all of this in browser SessionStorage, and opens form for user to enter client secret
- Once user enters secret which DA hits oauth-auth-url with client id, client secret and grant type, DA get access-token in response
- DA can store access-token in session storage ( NOT FIXED, CHECK SECURITY IMPLICATIONS )
- This will now open another page app.html wherein DA show fhir data etc.


