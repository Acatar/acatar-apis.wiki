To enroll a student in a course, all you need to do is create a [roster invitations event](https://github.com/Acatar/acatar-apis/wiki/Course-Events#roster-invitations). Note that your API user must have _full control_ access on the course that you are enrolling students in. Invitations to users who do not already exist in acatar will automatically result in an account invitation being created, as well.



> Following is the previous workflow, which is DEPRECATED and will be supported until 8/1/2016. If you are using this workflow, please adopt the workflow from above - it's waaaay easier :+1:

If you are looking to create a new user in the application and enroll the student in a course in succession, please use the following instructions as a guideline:

1. Call the [login api](https://github.com/Acatar/acatar-apis/wiki/Authentication#example-authentication-endpoint) and retrieve a `jwtAuthToken`.

2. Use this `jwtAuthToken` in an [Authorization Header](https://github.com/Acatar/acatar-apis/wiki/Making-Authenticated-API-Calls) for all the calls listed in the next few steps.

3. Check if the user you're trying to create already exists using the [find user by email api](https://github.com/Acatar/acatar-apis/wiki/Users#find-user-by-email-get).

4. If the user exists, store the users `_id` for usage in subsequent calls. *(note: this `_id` will be used in step 9)*

5. If the user does not exist, [create the user](https://github.com/Acatar/acatar-apis/wiki/Users#create-user-post). 
*(note: the `insertedUid` will be used in step 9)*

6. Identify the course you want to add the user to. Check out [List All Courses](https://github.com/Acatar/acatar-apis/wiki/Courses#list-all-courses-get). From the list of courses available, store the `_id` of the appropriate course for subsequent usage. *(note: this is the `courseUid`)*

7. Retrieve a [list of course groups](https://github.com/Acatar/acatar-apis/wiki/Course-Groups#list-course-groups-get) using the `_id` found in the previous step as the `courseUid` for this step. Filter this list by `type == 'STUDENT'` to identify the `STUDENT` group for this course and store the `_id` for the group. *(note: this is the `groupUid`)*

8. Add the user to the appropriate group. Use the `courseUid` from step 6 and the `groupUid` from step 7. Check out [Add user(s) to group](https://github.com/Acatar/acatar-apis/wiki/Course-Group-Users#add-users-to-a-group-post) api.

9. Add a membership to this user using the [add local membership](https://github.com/Acatar/acatar-apis/wiki/User-Membership#add-local-membership-post) api. 


> Note: Adding a membership for the first time to a user will send the user an email with instructions on how to set their password and login to the learning environment. Subsequent calls to that api for the same user will have no effect.
