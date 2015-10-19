If you are looking to create a new user in the application and enroll the student in a course in succession, please use the following instructions as a guideline:

1. Call the [login api](https://github.com/Acatar/acatar-apis/wiki/Authentication#example-authentication-endpoint) and retrieve a `jwtAuthToken`.

2. Use this `jwtAuthToken` in an [Authorization Header](https://github.com/Acatar/acatar-apis/wiki/Making-Authenticated-API-Calls#example-request-with-authorization-header) for all the calls listed in the next few steps.

3. Check if the user you're trying to create already exists using the [find user by email api](https://github.com/Acatar/acatar-apis/wiki/Users#find-user-by-email-get).

4. If the user does not exist, [create the user](https://github.com/Acatar/acatar-apis/wiki/Users#create-user-post).

5. Retrieve a [list of groups](https://github.com/Acatar/acatar-apis/wiki/Groups#list-group-get) and identify the student group that the user needs to be added to. *(Note: There will be different set of [groups](https://github.com/Acatar/acatar-apis/wiki/Groups) for each course)*

6. Add the user to the identified group in the previous step using the [add user to group](https://github.com/Acatar/acatar-apis/wiki/User-Groups#add-user-to-group-patch) api.

7. Add a membership to this user using the [add local membership](https://github.com/Acatar/acatar-apis/wiki/User-Membership#add-local-membership-post) api. 


> Note: Adding a membership for the first time to a user will send the user an email with instructions on how to set their password and login to the learning environment.
