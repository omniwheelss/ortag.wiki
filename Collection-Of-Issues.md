### 02-08-2018
`select device_date_stamp, live_data, gps_status, latitude, longitude,speed, ign, gps_move_status from device_data `
`where imei = 861359037459292  and date (device_date_stamp) = '2018-08-02'`
`order by id asc `

Speed above 30km when ign 0

