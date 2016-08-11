# com.plus.sg.Parsers.NEA.NEA_2HRNWCST
### Summary
A parser written to retrieve data from NEA's _2-Hour Nowcast_ dataset.

### Usage
Create a new instance of the class using `new NEA_2HRNWCST(Context context)`, then use `.Fetch()` to retrieve the data.

`//Example code for creating a new instance of the class`

`NEA_2HRNWCST parser = new NEA_2HRNWCST(this);`

Data is stored in the following variables:
* `Array_Area`, of type `ArrayList<String>` 

_Stores the names of areas in Singapore._
* `Array_Latitude`, of type `ArrayList<String>` 

_Stores the latitudes of areas in Singapore._
* `Array_Longitude`, of type `ArrayList<String>` 

_Stores the longitudes of areas in Singapore._
* `Array_Forecast`, of type `ArrayList<String>` 

_Stores the forecast data for areas in Singapore._
* `ForecastIssue_Date`, of type `String` 

_Stores the date of forecast issue._
* `ForecastIssue_Time`, of type `String` 

_Stores the time of forecast issue._
