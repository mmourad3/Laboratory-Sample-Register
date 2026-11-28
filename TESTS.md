# Test Record

Note that [Enter] means pressing Enter without writing a value

The tests are performed in the order shown below

After testing each feature we save the samples so that the other person can continue testing their feature using the same data

Start the program without an existing samples.json file

## Feature 1: Sample Registration and Status Updates (Yasser Assi)

Initially no samples are registered

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|1|View samples|Choice: 3|No samples registered|"No samples registered"|Pass |
|2|Register a sample | Choice: 1, ID: s1, Type: blood |Sample registered with Received status |"Sample registered successfully" |Pass |
|3|Register a duplicate ID | Choice: 1, ID: s1|Duplicate ID rejected|"This sample already exists" |Pass |
|4|Empty ID | Choice: 1, ID: [Enter] | Empty ID rejected|"ID cannot be empty" |Pass|
|5|Empty type |Choice: 1, ID: s2, Type: [Enter] |Empty type rejected |"Type cannot be empty"|Pass |
|6|Skip Processing status |Choice: 2, ID: s1, Status: C |Status change rejected |"Invalid changing of status. Status order is R, P, C" |Pass |
|7|Change status to Processing |Choice: 2, ID: s1, Status: P |Status changed to Processing |"Status changed to Processing" |Pass |
|8|Change to current status |Choice: 2, ID: s1, Status: P |Status remains Processing |"Sample is already 'Processing'" |Pass |
|9|Unknown sample ID |Choice: 2, ID: s99 |Sample not found |"Sample not found"|Pass |
|10|Invalid status input |Choice: 2, ID: s1, Status: L |Invalid status rejected |"Invalid status. Enter P or C" |Pass |
|11|View registered samples |Choice: 3 |Only s1 is displayed |"ID: s1, Type: blood, Status: Processing, Readings: []" |Pass |

## Feature 2: Readings and Statistics (Melissa Mourad)

Currently s1 is in Processing status with no readings

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|12|Non-numeric reading |Choice: 4, ID: s1, Reading: x |Invalid reading rejected |"Invalid reading. Must be numeric value"|Pass |
|13|Add readings |Choice: 4 (twice), ID: s1, Readings: 5, 8|Readings added |"Reading added successfully" (twice)|Pass |
|14|Complete sample with less than 3 readings |Choice: 2, ID: s1, Status: C |Status change rejected |"At least three readings are required"|Pass |
|15|View statistics before completion |Choice: 5, ID: s1 |Cannot view statistics before completion |"Sample must be 'Completed' to get statistics"|Pass |
|16|Add more readings |Choice: 4 (six times), ID: s1, Readings: 10, 15, 20, 25, 30, 35| Readings added |"Reading added successfully" (six times)|Pass |
|17|Complete with at least 3 readings |Choice: 2, ID: s1, Status: C|Status changed to Completed |"Status successfully changed to 'Completed'"|Pass|
|18|View statistics|Choice: 5, ID: s1 |Mean: 18.50, Min: 5, Max: 35|"Mean: 18.50, Min: 5.0, Max: 35.0"|Pass |
|19|Add reading while Completed |Choice: 4, ID: s1, Reading: 40| Reading rejected |"Sample must be 'Processing' to add readings"|Pass|
|20|Change status after completion |Choice: 2, ID: s1, Status: P |Status change rejected |"Invalid changing of status. Status order is R, P, C"|Pass|
|21|Register another sample |Choice: 1, ID: s2, Type: dust|Sample registered with Received status|"Sample registered successfully"|Pass|
|22|Add reading while Received |Choice: 4, ID: s2, Reading: 10|Reading rejected |"Sample must be 'Processing' to add readings"|Pass|

## Feature 3: Out-of-Range Readings (Melissa Mourad)

The longest consecutive run from Feature 4 (Yasser Assi) is also tested here since both results are displayed when selecting choice 6

Currently s1 has the readings 5, 8, 10, 15, 20, 25, 30, 35

Sample s2 has no readings

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|23|Some readings out of range |Choice: 6, ID: s1, Lower: 10, Upper: 20|Count: 5, Longest streak: 3|"Number of readings out of range: 5"<br>"Longest out of range readings streak: 3"|Pass|
|24|All readings within range |Choice: 6, ID: s1, Lower:0, Upper:40 |Count: 0, Longest streak: 0|"Number of readings out of range: 0"<br>"Longest out of range readings streak: 0"|Pass|
|25|All readings out of range|Choice: 6, ID: s1, Lower:40, Upper:50|Count: 8, Longest streak: 8|"Number of readings out of range: 8"<br>"Longest out of range readings streak: 8"|Pass|
|26|Readings equal to the limits|Choice: 6, ID: s1, Lower:5, Upper:35|Count: 0, Longest streak: 0|"Number of readings out of range: 0"<br>"Longest out of range readings streak: 0"|Pass|
|27|Equal lower and upper limits|Choice: 6, ID: s1, Lower:15, Upper:15|Count: 7, Longest streak: 4|"Number of readings out of range: 7"<br>"Longest out of range readings streak: 4"|Pass|
|28|Lower limit greater than upper limit|Choice: 6, ID: s1, Lower:20, Upper:10|Invalid limits rejected|"Lower limit cannot be greater than upper limit"|Pass|
|29|Non-numeric limit|Choice: 6, ID: s1, Lower:x|Invalid limit rejected|"Invalid limit values. Must be numeric values" |Pass|
|30|Sample with no readings |Choice: 6, ID: s2|Sample has no readings|"Sample has no readings"|Pass|
|31|Unknown sample ID |Choice: 6, ID: s12 |Sample not found|"Sample not found"|Pass|

## Feature 4: Longest Consecutive Run and Sample Filtering (Yasser Assi)

The longest consecutive run was tested with Feature 3 since both use the same menu option

Currently s1 is Completed and s2 is Received

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|32|Register another sample |Choice: 1, ID: s3, Type: blood|Sample registered with Received status|"Sample registered successfully"|Pass |
|33|Change status of s2|Choice: 2, ID: s2, Status: P|Status changed to Processing |"Status changed to Processing"|Pass|
|34|Filter by type|Choice: 7, Option: T, Type: blood|s1 and s3 displayed|"ID: s1, Type: blood, Status: Completed, Readings: [5.0, 8.0, 10.0, 15.0, 20.0, 25.0, 30.0, 35.0]"<br>"ID: s3, Type: blood, Status: Received, Readings: []"|Pass|
|35|Filter by unknown type| Choice: 7, Option: T, Type: water|No matching samples |"No match found"|Pass|
|36|Filter by Completed status|Choice: 7, Option: S, Status: C|Only s1 displayed|"ID: s1, Type: blood, Status: Completed, Readings: [5.0, 8.0, 10.0, 15.0, 20.0, 25.0, 30.0, 35.0]"|Pass|
|37|Filter by Processing status|Choice: 7, Option: S, Status: P|Only s2 displayed |"ID: s2, Type: dust, Status: Processing, Readings: []"|Pass|
|38|Filter by Received status |Choice: 7, Option: S, Status: R |Only s3 displayed |"ID: s3, Type: blood, Status: Received, Readings: []"|Pass|
|39|Invalid filtering option |Choice: 7, Option: P |Invalid option rejected|"Invalid filtering option. Enter T or S"|Pass|
|40|Invalid status input |Choice: 7, Option: S, Status: L |Invalid status rejected |"Invalid status. Enter R, P or C"|Pass|

## Save and Load

### Save (Melissa Mourad)

Currently three samples are registered: s1, s2 and s3
Sample s1 is Completed, s2 is Processing and s3 is Received.

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
|41|Save registered samples |Choice: 8|Samples saved successfully|"Samples saved successfully"|Pass|
|42|Check saved data| Open samples.json| All three samples are saved with their correct data| All three samples saved with their correct data|Pass|
|43|Add a reading to s2 |Choice: 4, ID: s2, Reading: 100|Reading added|"Reading added successfully"|Pass|
|44|Save again|Choice: 8 |Samples saved successfully |"Samples saved successfully"|Pass|
|45|Check updated saved data |Open samples.json|s2 now has the reading 100|s2 has readings [100.0]|Pass|

### Load (Yasser Assi)

No. | Test | Input | Expected Result | Actual Result | Pass/Fail |
|-|-|-|-|-|-|
| | | | | | |