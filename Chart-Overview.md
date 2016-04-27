### Dynamically Generated Charts

Charts for the explorer are created dynamically directly from the CSV files in the `_data` directory (the same files you edit via the web spreadsheet interface). This means that if you decided to add another indicator on the `Citywide Over Time` page, you would simply add a line to that spreadsheet, making sure to fill the required fields:
- Category
- Indicator
- dataType
- and at least one data point, otherwise the chart would be blank.

The remainder of the fields are optional, and will only populate if they have content within.

***

#####This screenshot shows how fields are populated in the application:

![screenshot](https://cloud.githubusercontent.com/assets/2152151/14852831/ce768b8a-0c56-11e6-9825-fbcd0fec59e7.jpg)


#### [Next: Maintaining & Updating Data](https://github.com/CityOfPhiladelphia/community-health-explorer/wiki/Maintaining-and-Updating-Data)