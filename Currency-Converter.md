# Task 3.1 ~ Currency Converter

## Program Implementation
![image](https://user-images.githubusercontent.com/60743070/80771844-9dd55280-8b4c-11ea-9eda-718abbf27fbf.png)


## Software Testing
| Test              | Data         | Expected      | Actual       | Comment                                                                                                                     |
|-------------------|--------------|---------------|--------------|-----------------------------------------------------------------------------------------------------------------------------|
| Pounds to Euros   | £5           | 7 Euros       | 7 Euros      | Works as expected                                                                                                           |
| Pounds to Euros   | £6           | 8.40 Euros    | 8.4 Euros    | This gave the correct answer to one decimal place, but is easily fixed by adding "0.00" in the brackets for the .ToString() |
| Pounds to Dollars | £5           | 9 Dollars     | 9 Dollars    | Works as expected                                                                                                           |
| Pounds to Dollars | £6           | 10.80 Dollars | 10.8 Dollars | This gave the correct answer to one decimal place, but is easily fixed by adding "0.00" in the brackets for the .ToString() |
| Pounds to Rupees  | £5           | 400 Rupees    | 400 Rupees   | Works as expected                                                                                                           |
| Pounds to Rupees  | £6           | 480 Rupees    | 480 Rupees   | Works as expected                                                                                                           |
| Quit Message Box  | Option - Yes | Ends program  | Ends program | Works as expected                                                                                                           |