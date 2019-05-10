### 'Bainbridge-Departures-Timestamp-Generation.ipynb'

#### Overview
I did a public records request through the Washington State Department of Transportation and they gave me a ton of data. This is what some of the data looked like:

| departure_terminal | arrival_terminal | scheduled_departure | actual_departure | Actual_Arrival | TransitTime | 
|--------------------|------------------|---------------------|------------------|----------------|-------------| 
| Edmonds            | Kingston         | 05:00.0             | 06:47.0          | 27:47.0        | 21          | 
| Kingston           | Edmonds          | 10:00.0             | 11:40.0          | 32:10.0        | 21          | 
| Southworth         | NULL             | 15:00.0             | NULL             | NULL           | NULL        | 
| Vashon             | Southworth       | 15:00.0             | 16:40.0          | 27:40.0        | 11          | 
| Bainbridge         | Colman           | 20:00.0             | 21:10.0          | 50:30.0        | 29          | 

The key thing to notice here is that `scheduled_departure` is represented as minutes past the hour with the top of the data set being the first sailing on January first of that year. In order to model this data I needed better timestamps. I first tried to just loop through the entire data set and keep track of when we go to a new hour (it is just when the previous `scheduled_departure` is greater than the current one) but I ran into an issue. The system has hour long windows where no ferries run. So when we go to a new hour whenever the previous `scheduled_departure` is greater than the current one we have no way of now if there was a blank hour in between them. I decided to make the problem smaller and focus only on Bainbridge departures and what I did was hard-code in all the schedule departures from Bainbridge and extrapolated out those scheduled departures into one years worth of departures. Then I put these timestamps on the data set and verified that the minutes past the hour on the timestamps matched the minutes in `scheduled_departure`.

Here is what some of the data looked with these timestamps (notice the `timestamps` column!):

| timestamps          | departure_terminal | arrival_terminal | scheduled_departure | actual_departure | Actual_Arrival | TransitTime  
|---------------------|--------------------|------------------|---------------------|------------------|----------------|------------- 
| 2013-01-01 00:55:00 | Bainbridge         | Colman           | 55:00.0             | 05:56.0          | 37:37.0        | 32.0         
| 2013-01-01 04:45:00 | Bainbridge         |                  | 45:00.0             |                  |                |              
| 2013-01-01 05:20:00 | Bainbridge         | Colman           | 20:00.0             | 19:01.0          | 49:40.0        | 30.0         
| 2013-01-01 06:20:00 | Bainbridge         |                  | 20:00.0             |                  |                |              
| 2013-01-01 07:05:00 | Bainbridge         |                  | 05:00.0             | 06:16.0          |                |              
