## Endpoints
1. https://pyramid-backend.herokuapp.com/api/token-auth
    * This endpoint will give you the token associated with your account. You need this token to be able to access your patient records and to create new records. 
    * Available Requests:
        * Post
    * Post Requests must contain objects as per the following example:
`
{
"username": your_user_name,
"password": your_password
}
`




2. https://pyramid-backend.herokuapp.com/api/patientrecords
    * This endpoint allows you to either create new records for your authenticated account, get all previous records (if no specific query entered) or get previous data based on a date-time query set as shown below
    * You must have your user token in the request's header for the request to be accepted
    * Available Requests:
        * Get, Post
    * Available Queries for Get Requests:
        * created_on__gte=yyyy-mm-ddThh:mm:ss
        * created_on__lte=yyyy-mm-ddThh:mm:ss
        * created_on__gt=yyyy-mm-ddThh:mm:ss
        * created_on__lt=yyyy-mm-ddThh:mm:ss
        * where gte = greater than or equal to, lte = greater than or equal to, gt = greater than, lt = less than
        * queries can be combined by putting '&' between them. 
(e.g. created_on__gte=yyyy-mm-ddThh:mm:ss&created_on__lte=yyyy-mm-ddThh:mm:ss)
        * Example query:
`
https://pyramid-backend.herokuapp.com/api/patientrecords?created_on__gte=2019-03-10T18:00:00&created_on__lte=2019-03-19T00:00:00
`
    * Post Requests contain the objects as per the example below:

`
{
"bp_diastolic": 71,
"bp_systolic": 120,
"heart_rate": 61,
"weight": 180,
"height": 183
}
`
