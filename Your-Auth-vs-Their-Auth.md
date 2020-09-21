# What makes OAuth so special?
Stress free authentication! Both for you and the user, what you will save in terms of password management and web security is invaluable, and what the user would save in terms of time and effort to create, memorize and maintain these accounts cannot be overstated. But sometimes you have to maintain distinctiveness and might require more information which is where your Auth comes to play through JWT.

## OAuth Flow, Literally.
- Register your application to get a client_id and client_secret.
- Ask the client if they want to sign in via a third party.
- Make a request to a third-party API endpoint.
- Redirect to a third party authentication endpoint.
- Receive authorization code (this allows you to request authorization to certain data specified in the code).
- Make a request to the access token endpoint.
- Receive access token (this token is what you would convert into useable data objects).

## Your Auth Flow.
- Build a database and schema for user storage.
- Build routes for registry and sign in.
- Build middleware for token and verification stage.
- Build a token for each sign in with header, payload (user data) and secret.
- Query users on registry to check for uniqueness.
- Query users on sign in to fetch data.
- Attach token with each sign in after expiration.