**Lab Report-2**

Student 1: Rahul Dhamerla – 16282037
Student-2: Teja Devarapalli - 16282634

Assignment: Create a single page application using bootstrap framework
1. The page should have two text fields that takes state code for example: MO and city name: Kansas City.
2. Pass those values and display weather details of the city like temperature, wind, pressure, humidity etc.
3. Also display the hourly forecast (any 2-3 details from the API) for 5 hours in the city entered.


Requirements:
-->Nodejs, Webstorm.

Open the project in Webstorm or go to the project folder using Command prompt.

Install bootstrap to use bootstrap frameworks to prevent using Bootstrap links.
Install Angular.

Commands needed to run in the console to install the above.
npm i bootstrap
npm i @angularcli

1. Block diagram:

Block diagram of Weather forecast application
![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/codebreakers/master/weather-cbs/Weather%20forecast%20-%20CBS%20(1).png)

**Introduction.**
The Weather Application shows 7 Parameters : Temperature, Humidity, wind, Pressure, Last updated weather data, current city time.It also displays the next 4 hrs temperature forecast.

**Setting the things up to start building the project.**

1. Installed bootstrap and angular in the project using NPM.

2. Created a service called Myservices to use the API services in the project.

Imported Httpclient class and created methods to use the API services.
![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/codebreakers/master/weather-cbs/myservice%20service%20ts.PNG)

2. Created the necessary child components: Weather, Temp

3. Preparing the parent app.module.ts
After creating the services and child components.
Import the components and Httpclientmodule
Include components in the declarations, Modules in imports and services in providers of Ngmodule.

![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/codebreakers/master/weather-cbs/app%20module%20ts.PNG)

4. We used parent and two child components to show the functionalities or we can also use only child components and map them to parent component.
5. To enter the state and city function, We have created a box as shown in the above application model.
City and State once entered then click on Go button then click() is triggered.
Which invokes two methods in app.component.ts check() and check1()
**app.component.html**
![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/codebreakers/master/weather-cbs/app%20component%20html.PNG)

The check method calls the methods which were declared in service for API. Passes the city and state variables to API and result Json data is stored in two object "resultdata", "Hourlydata".

**app.component.ts**
![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/codebreakers/master/weather-cbs/app%20component%20ts.PNG)

Inorder to use to this objects, We are passing them to child component in the child call itself as shown above.

6. Temperature, wind, humidity, pressure display block.
Inorder to use the input objects from parent component,Using Input function we are storing them in a different objects.
We have declared the same object names in child and parent.
Inorder to use this objects, We are passing them to child component in the child call itself as shown below.
**app.component.html**
![GitHub](https://raw.githubusercontent.com/Tejadevarapalli/codebreakers/master/weather-cbs/app%20component%20html.PNG)

7. Retrieving the JSON data. 
We have taken the resultdata and hourlydata object JSON data, Checked the JSON parameters in browser console and used the parameters as shown in the below screenshots.
**temp.component.html**
![GitHub](https://raw.github.com/Tejadevarapalli/codebreakers/master/weather-cbs/temp%20component%20html.PNG)
**temp.component.ts**
![GitHub](https://raw.github.com/Tejadevarapalli/codebreakers/master/weather-cbs/temp%20component%20ts.PNG)
**weather.component.html**
![GitHub](https://raw.github.com/Tejadevarapalli/codebreakers/master/weather-cbs/weather%20component%20html.PNG)
**weather.component.ts**
![GitHub](https://raw.github.com/Tejadevarapalli/codebreakers/master/weather-cbs/weather%20component%20ts.PNG)

**Output:**

![Github](https://raw.github.com/Tejadevarapalli/codebreakers/master/weather-cbs/application.PNG)	

![Github](https://raw.github.com/Tejadevarapalli/codebreakers/master/weather-cbs/result.PNG)

References:
1. https://codepen.io/pens/
2. https://bootstrapmade.com/
3. https://www.tutorialspoint.com/

