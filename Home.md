# DVLA Project Overview
## Vehicle details matching to from Excel/CSV files against Gov.uk vehicles site.

Write a Service Layer to do the following:

## Part 1. Scan a configured directory in file system which will return the following information

- File name
- File mime type
- File size
- File extension

Use a directory containing 10 files, excel or csv
Provide a way to retrieve certain supportive mime type files

eg: Toyota_file1.xlsx = SL67 HWH, TOYOTA, WHITE

----------------------------------------------------------------------------------------------------------------

## Part 2 - Write a Selenium / Cucumber framework to do the following

1. Use the above service layer bean to get your supported files (excel or csv files)

2. Go through the file and read the vehicle registration details in the file

3. Open a webpage - www.gov.uk/get-vehicle-information-from-dvla

Go through all of the vehicles from the excel or csv file

4. On the vehicle details page, make sure the details match with the expected output in your excel or csv file.
Vehicle details page: vehicleenquiry.service.gov.uk/ViewVehicle

# Key requirements

Write appropriate JUnit test, use design patterns where appropriate.
Contain clear an precise logging and comments
Provide a screenshot of the output when you run part 2 of the test locally

Finally, update all your code and documentation to your Github account.

Duration - 48 hours.
----------------------------------------------------------------------------------------------------------------

# Documentaion
Design Pattern - Strategic POM model.

