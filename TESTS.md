# Test Record

Note that [Enter] means pressing Enter without writing a value

The tests are performed in the order shown below

After testing each feature we save the samples so that the other person can continue testing their feature using the same data

Start the program without an existing samples.json file

## Feature 1: Sample Registration and Status Updates (Yasser Assi)

Initially no samples are registered

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|1|Invalid menu choice |Choice: 99|Invalid choice rejected|"Invalid choice. Enter a number from 1 to 10"|Pass|
|2|View samples|Choice: 3|No samples registered|"No samples registered"|Pass |
|3|Register a sample | Choice: 1, ID: s1, Type: blood |Sample registered with Received status |"Sample registered successfully" |Pass |
|4|Register a duplicate ID | Choice: 1, ID: s1|Duplicate ID rejected|"This sample already exists" |Pass |
|5|Empty ID | Choice: 1, ID: [Enter] | Empty ID rejected|"ID cannot be empty" |Pass|
|6|Empty type |Choice: 1, ID: s2, Type: [Enter] |Empty type rejected |"Type cannot be empty"|Pass |
|7|Skip Processing status |Choice: 2, ID: s1, Status: C |Status change rejected |"Invalid changing of status. Status order is R, P, C" |Pass |
|8|Change status to Processing |Choice: 2, ID: s1, Status: P |Status changed to Processing |"Status changed to Processing" |Pass |
|9|Change to current status |Choice: 2, ID: s1, Status: P |Status remains Processing |"Sample is already 'Processing'" |Pass |
|10|Unknown sample ID |Choice: 2, ID: s99 |Sample not found |"Sample not found"|Pass |
|11|Invalid status input |Choice: 2, ID: s1, Status: L |Invalid status rejected |"Invalid status. Enter P or C" |Pass |
|12|View registered samples |Choice: 3 |Only s1 is displayed |"ID: s1, Type: blood, Status: Processing, Readings: []" |Pass |


## Feature 2: Readings and Statistics (Melissa Mourad)

Currently s1 is in Processing status with no readings

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|13|Non-numeric reading |Choice: 4, ID: s1, Reading: x |Invalid reading rejected |"Invalid reading. Must be numeric value"|Pass |
|14|Add readings |Choice: 4 (twice), ID: s1, Readings: 5, 8|Readings added |"Reading added successfully" (twice)|Pass |
|15|Complete sample with less than 3 readings |Choice: 2, ID: s1, Status: C |Status change rejected |"At least three readings are required"|Pass |
|16|View statistics before completion |Choice: 5, ID: s1 |Cannot view statistics before completion |"Sample must be 'Completed' to get statistics"|Pass |
|17|Add more readings |Choice: 4 (six times), ID: s1, Readings: 10, 15, 20, 25, 30, 35| Readings added |"Reading added successfully" (six times)|Pass |
|18|Complete with at least 3 readings |Choice: 2, ID: s1, Status: C|Status changed to Completed |"Status successfully changed to 'Completed'"|Pass|
|19|View statistics|Choice: 5, ID: s1 |Mean: 18.50, Min: 5, Max: 35|"Mean: 18.50, Min: 5.0, Max: 35.0"|Pass |
|20|Add reading while Completed |Choice: 4, ID: s1, Reading: 40| Reading rejected |"Sample must be 'Processing' to add readings"|Pass|
|21|Change status after completion |Choice: 2, ID: s1, Status: P |Status change rejected |"Invalid changing of status. Status order is R, P, C"|Pass|
|22|Register another sample |Choice: 1, ID: s2, Type: dust|Sample registered with Received status|"Sample registered successfully"|Pass|
|23|Add reading while Received |Choice: 4, ID: s2, Reading: 10|Reading rejected |"Sample must be 'Processing' to add readings"|Pass|

## Feature 3: Out-of-Range Readings (Melissa Mourad)

The longest consecutive run from Feature 4 (Yasser Assi) is also tested here since both results are displayed when selecting choice 6

Currently s1 has the readings 5, 8, 10, 15, 20, 25, 30, 35

Sample s2 has no readings

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|24|Some readings out of range |Choice: 6, ID: s1, Lower: 10, Upper: 20|Count: 5, Longest streak: 3|"Number of readings out of range: 5"<br>"Longest out of range readings streak: 3"|Pass|
|25|All readings within range |Choice: 6, ID: s1, Lower:0, Upper:40 |Count: 0, Longest streak: 0|"Number of readings out of range: 0"<br>"Longest out of range readings streak: 0"|Pass|
|26|All readings out of range|Choice: 6, ID: s1, Lower:40, Upper:50|Count: 8, Longest streak: 8|"Number of readings out of range: 8"<br>"Longest out of range readings streak: 8"|Pass|
|27|Readings equal to the limits|Choice: 6, ID: s1, Lower:5, Upper:35|Count: 0, Longest streak: 0|"Number of readings out of range: 0"<br>"Longest out of range readings streak: 0"|Pass|
|28|Equal lower and upper limits|Choice: 6, ID: s1, Lower:15, Upper:15|Count: 7, Longest streak: 4|"Number of readings out of range: 7"<br>"Longest out of range readings streak: 4"|Pass|
|29|Lower limit greater than upper limit|Choice: 6, ID: s1, Lower:20, Upper:10|Invalid limits rejected|"Lower limit cannot be greater than upper limit"|Pass|
|30|Non-numeric limit|Choice: 6, ID: s1, Lower:x|Invalid limit rejected|"Invalid limit values. Must be numeric values" |Pass|
|31|Sample with no readings |Choice: 6, ID: s2|Sample has no readings|"Sample has no readings"|Pass|
|32|Unknown sample ID |Choice: 6, ID: s12 |Sample not found|"Sample not found"|Pass|

## Feature 4: Longest Consecutive Run and Sample Filtering (Yasser Assi)

The longest consecutive run was tested with Feature 3 since both use the same menu option

Currently s1 is Completed and s2 is Received

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|33|Register another sample |Choice: 1, ID: s3, Type: blood|Sample registered with Received status|"Sample registered successfully"|Pass |
|34|Change status of s2|Choice: 2, ID: s2, Status: P|Status changed to Processing |"Status changed to Processing"|Pass|
|35|Filter by type|Choice: 7, Option: T, Type: blood|s1 and s3 displayed|"ID: s1, Type: blood, Status: Completed, Readings: [5.0, 8.0, 10.0, 15.0, 20.0, 25.0, 30.0, 35.0]"<br>"ID: s3, Type: blood, Status: Received, Readings: []"|Pass|
|36|Filter by unknown type| Choice: 7, Option: T, Type: water|No matching samples |"No match found"|Pass|
|37|Filter by Completed status|Choice: 7, Option: S, Status: C|Only s1 displayed|"ID: s1, Type: blood, Status: Completed, Readings: [5.0, 8.0, 10.0, 15.0, 20.0, 25.0, 30.0, 35.0]"|Pass|
|38|Filter by Processing status|Choice: 7, Option: S, Status: P|Only s2 displayed |"ID: s2, Type: dust, Status: Processing, Readings: []"|Pass|
|39|Filter by Received status |Choice: 7, Option: S, Status: R |Only s3 displayed |"ID: s3, Type: blood, Status: Received, Readings: []"|Pass|
|40|Invalid filtering option |Choice: 7, Option: P |Invalid option rejected|"Invalid filtering option. Enter T or S"|Pass|
|41|Invalid status input |Choice: 7, Option: S, Status: L |Invalid status rejected |"Invalid status. Enter R, P or C"|Pass|

## Save and Load

### Save (Melissa Mourad)

Currently three samples are registered: s1, s2 and s3

Sample s1 is Completed, s2 is Processing and s3 is Received.

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|42|Save registered samples |Choice: 8|Samples saved successfully|"Samples saved successfully"|Pass|
|43|Check saved data| Open samples.json| All three samples are saved with their correct data| All three samples saved with their correct data|Pass|
|44|Add a reading to s2 |Choice: 4, ID: s2, Reading: 100|Reading added|"Reading added successfully"|Pass|
|45|Save again|Choice: 8 |Samples saved successfully |"Samples saved successfully"|Pass|
|46|Check updated saved data |Open samples.json|s2 now has the reading 100|s2 has readings [100.0]|Pass|


### Load (Yasser Assi)

Currently three samples are saved in samples.json

Sample s2 has the reading 100

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|47|Register an unsaved sample|Choice: 1, ID: s4, Type: water|Sample registered |"Sample registered successfully"|Pass|
|48|Add an unsaved reading|Choice: 4, ID: s2, Reading: 200|Reading added |"Reading added successfully"|Pass |
|49|Cancel loading |Choice: 9, Confirmation: N|Load cancelled |"Load cancelled"|Pass |
|50|View samples after cancelling |Choice: 3 |All four samples remain and s2 has both readings |"Registered samples:"<br>"ID: s1, Type: blood, Status: Completed, Readings: [5.0, 8.0, 10.0, 15.0, 20.0, 25.0, 30.0, 35.0]"<br>"ID: s2, Type: dust, Status: Processing, Readings: [100.0, 200.0]"<br>"ID: s3, Type: blood, Status: Received, Readings: []"<br>"ID: s4, Type: water, Status: Received, Readings: []"|Pass|
|51|Invalid confirmation|Choice: 9, Confirmation: X|Invalid choice rejected|"Invalid choice. Enter Y/Yes or N/No"|Pass |
|52|Load saved samples |Choice: 9, Confirmation: Y|Samples loaded successfully |"Samples loaded successfully"|Pass |
|53|Check loaded samples |Choice: 3 |Only s1, s2 and s3 displayed with their saved data |"Registered samples:"<br>"ID: s1, Type: blood, Status: Completed, Readings: [5.0, 8.0, 10.0, 15.0, 20.0, 25.0, 30.0, 35.0]"<br>"ID: s2, Type: dust, Status: Processing, Readings: [100.0]"<br>"ID: s3, Type: blood, Status: Received, Readings: []"| Pass|
|54|Check automatic loading|Choice: 10 then restart program and select Choice: 3 |Saved samples loaded automatically and all three samples displayed with their saved data |"Samples loaded successfully"<br>"Registered samples:"<br>"ID: s1, Type: blood, Status: Completed, Readings: [5.0, 8.0, 10.0, 15.0, 20.0, 25.0, 30.0, 35.0]"<br>"ID: s2, Type: dust, Status: Processing, Readings: [100.0]"<br>"ID: s3, Type: blood, Status: Received, Readings: []"|Pass|
|55|Load missing file |Rename samples.json then Choice: 9, Confirmation: Y|No saved file found |"No saved file found"|Pass|
|56|View samples after loading a missing file |Choice: 3 |Existing samples remain unchanged |"Registered samples:"<br>"ID: s1, Type: blood, Status: Completed, Readings: [5.0, 8.0, 10.0, 15.0, 20.0, 25.0, 30.0, 35.0]"<br>"ID: s2, Type: dust, Status: Processing, Readings: [100.0]"<br>"ID: s3, Type: blood, Status: Received, Readings: []"|Pass|

After testing we rename the saved file back to samples.json