# Web and Mobile Programming

## Mobile Computing

## Developing earthquake information application for Android

In this lesson, I have learned different concepts like Restful Services, fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async and usage of List View.

## Task

Earthquake Info App: 
Create a mobile application with the following requirements.

1.The main activity should be a list of earthquakes with information

2.On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.

3.Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.java file and AndroidManifest.xml to complete the functionality.

API endpoint: https://earthquake.usgs.gov/fdsnws/event/1/

### TODO:1 Create a URL from the requestUrl string and make a GET request to it.

- The endpoint url is stored in a string "requestUrl" and then create an object for this url to get it.

![](https://user-images.githubusercontent.com/36616708/113958012-f0e86880-97e5-11eb-971d-f9b737729d42.png)

### TODO:2 Read from the Url Connection and store it as a string(jsonResponse)

- Open the URL connection.
- Reading the inputStream from the api using BufferedReader.
- Append the data to the StringBuilder by parsing the data.
- Close the connection

![](https://user-images.githubusercontent.com/36616708/113958196-4755a700-97e6-11eb-9518-cca9d04cf01d.png)

### TODO:3 Parse the jsonResponse string obtained in step 2 above into JSONObject to extract the values of
           "mag","place","time","url"for every earth quake and create corresponding Earthquake objects with them
           Add each earthquake object to the list(earthquakes) and return it.

- Parse the JSON data.
- After extracting JSONObject we will get "mag","place","time","url" Features Array.
- Extract the details by parsing it through the JSONObject.
- Add these details to the List.

![](https://user-images.githubusercontent.com/36616708/113958917-833d3c00-97e7-11eb-85c8-bea0c9d7efb2.png)

### TODO:4 Create a new intent to view the earthquake URI. Send the intent to launch a new activity.

![](https://user-images.githubusercontent.com/36616708/113959098-dc0cd480-97e7-11eb-9cfe-c103570e3128.png)

### TODO: 5 Adding internet permission to the application to get the data from remote api.

![](https://user-images.githubusercontent.com/36616708/113959148-fba3fd00-97e7-11eb-9b19-004c70a1d832.png)

### Layouts:

![](https://user-images.githubusercontent.com/36616708/113959306-3ad24e00-97e8-11eb-8280-77eb47b832b9.png)

![](https://user-images.githubusercontent.com/36616708/113959458-897fe800-97e8-11eb-8bfc-0a50743be5ec.png)

![](https://user-images.githubusercontent.com/36616708/113959636-da8fdc00-97e8-11eb-8c5b-585a26b2544f.png)

### OUTPUT:

![](https://user-images.githubusercontent.com/36616708/113960092-8802ef80-97e9-11eb-9404-5f717b611cfc.png)

![](https://user-images.githubusercontent.com/36616708/113960235-cbf5f480-97e9-11eb-802f-320a4316d161.png)

![](https://user-images.githubusercontent.com/36616708/113960391-0c557280-97ea-11eb-9e28-308beee60462.png)

Thank you !!!