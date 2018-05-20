@Bill et. all please find the tableau pic above displaying the four data sets and following are the info about those data sets and fields

1. Mapping meter count = Parking Meters + Parking transaction data (2015-2017)
   1. Parking Meters -
       1. Longitude x/ Latitude y/
   2. Parking transaction data (2015-2017) -
       1. Longitude and latitude
       2. count (meter ids)
       3. meter_id <inner join> pole 
2. Geotab data (Searching For Parking) - How many people are trying to park with different time frames
   1. sum (Avg. time to park searching)
   2. Avg (Total searching )
   3. Parking geohash
   4. Distinct value Longitude
   5. Distinct value Latitude
   6. localtion and hourly, avg park time
3. Violations (Columbus City Parking Violations and Ticket Status 2013-2018) + Parking meters
   1.     inner join (meter id)
   2.     Longitude / Latitude
   3.     count (ticket_id)
4. Points of interests
   1. POI Type (edited)
Our tech stack so far for the deck =  Python , Bokeh, Panda, Flask (Webframework), Dockers (coming)