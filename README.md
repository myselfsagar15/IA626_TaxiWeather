# IA626_SagarBangera
File name: trip_data_4.csv
NY Taxi Trip Data Analysis 
Project Overview
This project analyzes NYC taxi trip data, covering various aspects such as trip duration, geographic distribution, trip distances, and passenger patterns. The dataset includes details on pickup/dropoff locations, timestamps, fare information, and passenger counts.

## 1. What datetime range does your data cover? How many rows are there total?
- **Date Range:** *2013, 4, 1, 0, 0 to 2013, 5, 1, 2, 19, 25*
- **Total Rows:** * 15100468 *

## 2. What are the field names? Give descriptions for each field.
| Field Name         | Description  |
|--------------------|-------------|
| `medallion`       | Unique identifier for the taxi |
| `hack_license`    | Unique driver identifier |
| `vendor_id`       | Taxi company identifier (CMT/VTS) |
| `rate_code`       | Rate category for fare calculation |
| `store_and_fwd_flag` | Y/N - whether the trip was stored before being sent to the server |
| `pickup_datetime` | Start time of the trip |
| `dropoff_datetime` | End time of the trip |
| `passenger_count` | Number of passengers in the taxi |
| `trip_time_in_secs` | Duration of the trip in seconds |
| `trip_distance`   | Distance traveled in miles |
| `pickup_longitude` | Longitude of pickup location |
| `pickup_latitude`  | Latitude of pickup location |
| `dropoff_longitude` | Longitude of dropoff location |
| `dropoff_latitude`  | Latitude of dropoff location |

## 3. Give some sample data for each field.

medallion : ['91F6EB84975BBC867E32CB113C7C2CD5', 'EC34CD1B3797DFAFF3FE099BA87B6656', 'C1B9DA774DC2BBC6DE27CE994E7F44A0', '9BA84250355AB3FC031C9252D395BF8A', '205A696DF62AD03C88DA8C5EC5248639']
 hack_license : ['AD8751110E6292079EB10EB9481FE1A6', '8FE6A4AEDF89B6B4E19D2377FD3FB7D7',       'E1B595FD55E4C82C1E213EB17438107A', '16BB0D96A0DCC853AEC7F55C8D6C71E0', '579C41EA5EC846F8B641A42F9EE3E855']
 vendor_id : ['CMT', 'CMT', 'CMT', 'CMT', 'CMT']
 rate_code : ['1', '1', '1', '1', '1']
 store_and_fwd_flag : ['N', 'N', 'N', 'N', 'N']
 pickup_datetime : ['2013-04-04 18:47:45', '2013-04-05 07:08:34', '2013-04-04 17:59:50', '2013-04-04 18:12:01', '2013-04-04 20:12:57']
 dropoff_datetime : ['2013-04-04 19:00:25', '2013-04-05 07:17:34', '2013-04-04 18:21:48', '2013-04-04 18:25:24', '2013-04-04 20:29:55']
 passenger_count : ['1', '1', '1', '1', '1']
 trip_time_in_secs : ['759', '540', '1318', '799', '1017']
 trip_distance : ['2.50', '1.60', '3.60', '1.90', '3.60']
 pickup_longitude : ['-73.957855', '0', '-73.98288', '-73.978119', '-74.006371']
 pickup_latitude : ['40.76532', '0', '40.75499', '40.763451', '40.744755']
 dropoff_longitude : ['-73.976273', '0', '-74.009186', '-73.955666', '-73.961662']
 dropoff_latitude : ['40.785648', '0', '40.715374', '40.776642', '40.761082']
 
## 4. What MySQL data types/length would you need to store each of the fields?

| Field Name          | Datatypes  |
|---------------------|-------------|
| `medallion`        | VARCHAR(64) |
| `hack_license`     | VARCHAR(64) |
| `vendor_id`        | VARCHAR(8) |
| `rate_code`        | INT(2) |
| `store_and_fwd_flag` | VARCHAR(1) |
| `pickup_datetime`  | DATETIME |
| `dropoff_datetime` | DATETIME |
| `passenger_count`  | INT(2) |
| `trip_time_in_secs` | INT(6) |
| `trip_distance`    | Decimal(6,2) |
| `pickup_longitude` | Decimal(9,6) |
| `pickup_latitude`  | Decimal(9,6) |
| `dropoff_longitude` | Decimal(9,6) |
| `dropoff_latitude`  | Decimal(9,6) |

## 5. What is the geographic range of your data (min/max - X/Y)?

Min Latitude: -79.789551
Max Latitude: -71.914627
Min Longitude: 40.5
Max Longitude: 44.985409

![Screenshot 2025-03-05 225835](https://github.com/user-attachments/assets/42aa6099-332a-41f5-baf7-5e6afd58ccf3)


## 6. What is the average overall computed trip distance? (You should use Haversine Distance)

Average Trip Distance: 4.849 KM

a)  Draw a histogram of the trip distances binned anyway you see fit.

![Screenshot 2025-03-05 222859](https://github.com/user-attachments/assets/d7719dba-423d-48f2-81f0-3b429bbeef60)


## 7. What are the distinct values for each field? (If applicable)

vendor_id :	{'CMT', 'VTS'}
rate_code	: {'65', '6', '2', '7', '9', '5', '77', '1', '4', '8', '3', '208', '206', '0', '210'}
store_and_fwd_flag : {'', 'N', 'Y'}

## 8. For other numeric types besides lat and lon, what are the min and max values?

Trip Time (Seconds): Min = 0, Max = 10800
Trip Distance (Miles): Min = 0.0, Max = 100.0

## 9. Create a chart which shows the average number of passengers each hour of the day. (X-axis should have 24 hours)

![Screenshot 2025-03-05 223019](https://github.com/user-attachments/assets/67f6e797-5bd2-473e-b06a-e984de05fc5a)


## 10. Create a new CSV file which has only one out of every thousand rows.

File Created: snap_data.csv

## 11. Repeat step 9 with the reduced dataset and compare the two charts.

![Screenshot 2025-03-05 223118](https://github.com/user-attachments/assets/c81c23d7-6252-467a-ad96-9dfc3e75c75d)

