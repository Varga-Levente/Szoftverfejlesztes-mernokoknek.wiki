# Endpoints

## Base URL: [http://cinemapp.vlevente.me:8080/api/v1](http://cinemapp.vlevente.me:8080/api/v1/)


## /movie

- **[GET] /getAll**
	- Get all movies with all data
- **[POST] /add**
	- Add new movie using JSON object
		```JSON
		{
		"title":  "Meg 2: The Trench",
		"year":  "2023",
		"rating":  7,
		"overview":  "An exploratory dive into the deepest depths of the ocean of a daring research team spirals into chaos when a malevolent mining operation threatens their mission and forces them into a high-stakes battle for survival.",
		"poster_path":  "https://www.themoviedb.org/t/p/w600_and_h900_bestv2//4m1Au3YkjqsxF8iwQy0fPYSxE0h.jpg",
		"categories":  "Action;Science Fiction;Horror"
		}
		```
- **[GET] /getById/{id}**
	- Get movie all data by movie id
- **[GET] /getPopulars**
	- Get pupular movies (Rating >= 7)
- **[GET] /getByCategory/{category}**
	- Get movies all data with this category
- ~~**[DELETE] /reset**~~
	- This endpoint only works in the IDE
	- Loads default movies json file and stores it in the database
- **[DELETE] /removeAll**
	- This endpoint removes all movies from the database
- **[GET] /getCategories**
	- Get all categories (No duplicates)

## /user
- **[DELETE] /remove/{userId}**
	- Remove user by id
- **[GET] /getById/{id}**
	- Get user data by id (Authentication data not included)
- **[GET] /getAll**
	- Get all user data (Authentication data not included)

## /food
- **[GET] /getAll**
	- Get all food data
- **[POST] /add**
	- Add new food using JSON object
		```JSON
		{
		"name":"Pocorn",
		"description":"Tasty",
		"price":1000,
		"image":"URL"
		}
		```
- **[DELETE] /remove/{foodId}**
	- Remove food by id
- **[DELETE] /removeAll**
	- Remove all food [NOT RESTORABLE]
- **[GET] /getById/{foodId}**
	- Get food all data by id

## /foodCart
- **[GET] /addToCart/{userId}/{foodId}**
	- Add food item to user using foodId and userId
- **[DELETE] /clearCart/{userId}**
	- Clears user foodCart

## /auth
- **[POST] /signin**
	- This endpoint is used to log in the user using JSON LoginRequest object
		```JSON
		{
		"username":"zamboss",
		"password":"password"
		}
		```
	- The response is a JSON object
		```JSON
		{
		"id":  7,
		"fullName":  "zamboss",
		"username":  "Zam Boss",
		"email":  "zamboss@gyerecszni.ro",
		"roles":  [
		"ROLE_MODERATOR"
		],
		"accessToken":  "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ6YW1ib3NzIiwiaWF0IjoxNjk3ODMzODU1LCJleHAiOjE2OTc5MjAyNTV9.AvrsaGn1C356IFOvazQJuMGxY2fYzpeZTxiOGRkNvi0",
		"tokenType":  "Bearer"
		}
		```
	- Any other case the login is unsuccessful
- **[POST] /signup**
	- This endpoint is used to create new user
		```JSON
		{
		"fullName":"John Doe",
		"username":"JohnDoe",
		"email":"john.doe@inf.unideb.hu",
		"role":["mod"],
		"password":"password"
		}
		```
	- On a successful signup the response is a JSON object with a message
		```JSON
		{
		"message":  "User registered successfully!"
		}
		```
	- Other messages:
		- "message": "Error: Username is already taken!"
		- "message": "Error: Email is already in use!"
		- "message": "Error: Role is not found."
			- This means that the role is not found in the database or has been mistyped