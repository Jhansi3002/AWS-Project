"Static Weather Prediction Website on AWS"

Project Overview:
This project demonstrates the deployment of a static weather prediction website on the AWS Cloud using Amazon S3 and Amazon CloudFront.
The website is developed using HTML, CSS, and JavaScript. The static website files are stored in an Amazon S3 bucket and delivered through Amazon CloudFront.
The application allows users to enter an Indian city and retrieve weather information using the Open-Meteo API.

Objective:
Deploy a static website on AWS.
Host website files using Amazon S3.
Configure Amazon CloudFront for content delivery.
Integrate a weather API with a static website.
Gain practical experience with AWS cloud deployment.

Technologies Used:
Technology	Purpose
HTML	Website structure
CSS	Website styling and responsive layout
JavaScript	Application logic and API integration
Amazon S3	Static website hosting
Amazon CloudFront	Content delivery
Open-Meteo API	Weather data
OpenStreetMap Nominatim API	City geocoding

Application Features:
Search weather by Indian city
Display current temperature
Display current weather conditions
Display hourly weather forecast
Responsive web interface
Dynamic weather data using an API
Fallback sample data when API requests fail

AWS Architecture:
                 User
                   |
                   v
          Amazon CloudFront
                   |
                   v
              Amazon S3
                   |
                   v
          Static Website Files
        (HTML / CSS / JavaScript)
                   |
                   v
             External APIs
             /           \
            /             \
           v               v
   Open-Meteo API    Nominatim API
    Weather Data     City Location

Implementation:
1. Prepare Website
A static weather prediction website was prepared using HTML, CSS, and JavaScript.
The application contains a city search field and displays current weather information and an hourly forecast.

2. Create Amazon S3 Bucket
An Amazon S3 bucket was created to store the static website files.
The website files were uploaded to the bucket and static website hosting was configured.

3. Configure Amazon CloudFront
An Amazon CloudFront distribution was created with the S3 bucket configured as the origin.
CloudFront was used to distribute the website content and provide access through the CloudFront distribution URL.

4. Integrate Weather API
The website uses the Open-Meteo API to retrieve weather information.
When a user enters a city, the application first obtains the city's latitude and longitude through the geocoding service and then uses those coordinates to retrieve weather information.

5. Display Weather Data
JavaScript processes the API response and displays:
Current temperature
Weather condition
Location
Hourly temperature
Hourly weather conditions
The application also includes sample fallback data if an API request fails.

Project Workflow:

User enters city
       ↓
Geocoding API
       ↓
Latitude & Longitude
       ↓
Open-Meteo Weather API
       ↓
Weather Data
       ↓
JavaScript processes response
       ↓
Weather information displayed

Key Learnings:
Through this project, I gained hands-on experience with:
Static website hosting using Amazon S3
Uploading website files to S3
Configuring Amazon CloudFront
Using S3 as a CloudFront origin
Working with REST APIs
Retrieving and processing API responses using JavaScript
Deploying a web application on AWS

The project documentation specifically identifies S3 static hosting and CloudFront configuration as the main AWS learning outcomes.

Project Result:
The static weather prediction website was deployed using Amazon S3 and made accessible through Amazon CloudFront.
The application provides weather information for Indian cities by retrieving data from external APIs.

Future Improvements:
Add a custom domain using Amazon Route 53
Add HTTPS configuration
Provide more detailed weather information
Improve the user interface
Add additional weather metrics
Improve API error handling

Project Status: 
Completed

