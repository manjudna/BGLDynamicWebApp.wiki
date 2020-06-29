Weather Data App
Search by location
Powered by Open Map API the app gives users ability to search the weather by location.

Highlights:
	API - Weather Data REST Api - with Swashbuckle Swagger - Need to start this application first, since this API url is used to pull the weather data in react-redux weather App 
	API- Developed with ASP.NET (REST) Web Api Core 3.1,  For contract and interface documentation, and for testing Swagger is been used, 
	In-Memory caching implemented, with sliding and absolute expiration options,  
	SOLID principles followed mostly; Repository pattern implemented
	Added ‘HTTP Retry pattern’ with Polly ‘Nuget’ package, this helps to make http calls retry n number of times in n duration of time delay in case of failure.
	User Interface – along with the weather data it also gives user experience of animation if location entered has ‘rainy’ condition, additionally shows ‘cold’ theme if temperature is less than 16 degree other wise ‘warm’.
	Dockerised images with docker compose file. 
	Added integration test cases.
Weather Data Api

Try It: After downloading the api git repository, build and run the Api project.
1.	API Swagger
a. Open the browser and type https://localhost:44304/swagger/index.html
 
	b. Enter the City ‘London’ after clicking ‘Get’ -> ‘try out’ button, you    should see like below
 
c. Enter the invalid City ‘klskjdlfkjsdf’ after clicking ‘Get’ -> ‘try out’ button, you    should see like below, http status 404 – Not found is returned
 
Weather App
Weather App - User Interface for getting weather information by location, 
this is a independent Developed with React-Redux- with tests, stores the object in redux for centralized access, and also has info for CI-CD.
Note: please make sure you are running the api, before running the web app
Try It: after downloading git repo execute ‘npm install’ and then ‘npm start’ on ‘react-redux-weather’ folder weather app
1.	Landing Page
 Default weather location is ‘London’
 
2.	On the Home page, enter ‘Mysore’ in the location search input text box and click on Submit button
We can see ‘rain’ animation if the location has that weather condition
 


3.	On the Home page, enter ‘New York’ in the location search input text box and click on Submit button
We see the weather condition ‘warm’ if the current temperature is above 16 degree centigrade
 
4.	On the Home page, enter ‘invalidcity’ in the location search input text box and click on Submit button
We see error message comes up saying ’please enter valid city’ 
 


