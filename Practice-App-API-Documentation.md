## User Related Endpoints ##

### Drop Lesson - POST ###

- **Endpoint:** /user/enrolled/drop
- **Definition:** Users will drop lessons they want with their user ids and lesson ids. 
- **Query Parameters:** None
- **Body Data:** user_id: ObjectId, lesson_id: ObjectId and all of them are required
- **Example request body:**
```
{
      "user_id": "6280e289fed5174e18c40848",
      "lesson_id": "62800034ba1d9c19fee948e3"
  }
```
- **Example response body:** 
```
      "resultMessage": "Lesson is successfully dropped.",
           "user": {
                 "email": "email1",
                 "name": "name1",
                 "enrolledLessons": [
                      "627fc0d6ba1d9c19fee948c3",
                      "627fc0f4ba1d9c19fee948c4"
                 ],
                 "updatedAt": "2022-05-15T11:26:10.274Z",
                 "id": "6280e289fed5174e18c40848"
           },
           "lesson": {
                 "name": "lesson4",
                 "category_id": "62800034ba1d9c19fee948e3",
                 "id": "62800034ba1d9c19fee948e3"
           }
  }
```
[Postman Documentation](https://documenter.getpostman.com/view/17951279/UyxjFRYY)

### Enroll Lesson - POST ###

- **Endpoint:** /user/enroll
- **Definition:** Users will enroll lessons they want with their user ids and lesson ids. 
- **Query Parameters:** None
- **Body Data:** user_id: ObjectId, lesson_id: ObjectId and all of them are required
- **Example request body:**
```
{
  "user_id": "62875e31bda2ad3f5a542a72",
  "lesson_id": "6287b549fb9a4a0a6de05caf"
}
```
- **Example response body:** 
```
{
  "resultMessage": "Lesson is successfully dropped.",
  "user": {
    "attendedEvents": [],
    "email": "hasancan@gmail.com",
    "name": "hasan",
    "enrolledLessons": [
      "6287b549fb9a4a0a6de05caf"
    ],
    "createdAt": "2022-05-20T09:24:01.375Z",
    "updatedAt": "2022-05-20T15:48:09.891Z",
    "id": "62875e31bda2ad3f5a542a72"
  },
  "lesson": {
    "name": "Lesson1",
    "category_id": "62855d4acf6a0fb2ca9351d7",
    "id": "6287b549fb9a4a0a6de05caf"
  }
}
```
[Postman Documentation](https://documenter.getpostman.com/view/20983805/UyxohPhD)


## Category Related Endpoints ##

### Search Category by Name - GET ###

- **Endpoint:** /category/filter
- **Definition:** Users can search categories by providing keyword. 
- **Query Parameters:** filter is required
- **Body Data:** none
- **Example request query:** 
```
'http://localhost:3000/category/filter?title=mat' 
```
- **Example response body:** 
```
{
  "resultMessage": "Categories are successfully filtered by title.",
  "categories": [
    {
      "id": "62855d5bcf6a0fb2ca9351da",
      "title": "Mathematics",
      "description": "Mathematics is an area of knowledge that includes the study of such topics as numbers, formulas and related structures (algebra), shapes and spaces in which they are contained (geometry), and quantities and their changes. There is no general consensus about its exact scope or epistemological status.",
      "lectures": []
    }
  ]
}
```
[Postman Documentation](https://documenter.getpostman.com/view/20983805/UyxnEjoj)


