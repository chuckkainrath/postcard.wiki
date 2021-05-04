## Photo Routes
| Method   | Route   | Purpose               |
| -------------- | ----------- | --------------------- |
| GET            | /photos     | Get all public photos |
| GET            | /photos/:photo_id  |  Get a single picture  |
| POST           | /photos     | Post a picture |
| DELETE         | /photos/:photo_id  | Delete a picture |

## Postcard Routes
| Method | Route | Purpose |
| -------------- | ----------- | --------------------- |
| GET   | /postcards | Get all postcards |
| GET   | /postcards/:postcard_id | Get a single postcard |
| POST | /postcards | Post a postcard |
| DELETE | /postcards/:postcard_id | Delete a postcard |

## User Routes
| Method         | Route       | Purpose               |
| -------------- | ----------- | --------------------- |
| GET            | /users/:user_id| Get a users profile info and photos |

## Bonus - Likes
| Method | Route | Purpose |
| -------------- | ----------- | --------------------- |
| GET | /likes   | Get images a user has liked |
| POST | /likes/:photo_id | Like an image |
| DELETE | /likes/:photo_id | Unlike an image |

## Bonus - Followers
| Method | Route | Purpose |
| -------------- | ----------- | --------------------- |
| GET  | /followers | Get all users a person is following |
| POST | /followers/:user_id | Follow a user |
| DELETE | /followers/:user_id | Unfollow a user |