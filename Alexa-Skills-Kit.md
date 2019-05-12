Within the Alexa Skills Kit I created four intents. Here is information on each of them.

## `Track_Ferry` intent 
This intent is directed to the ‘get_track_ferry_response()’ method in the ferry-skill lambda function. It returns information about where the ferry currently is and when it is scheduled to arrive or depart.

These are the utterances I made for this intent:
* when do you think the next {num_departures} ferries to {arrival_city} will leave
* how late will the next {num_departures} boats to {arrival_city} be
* how late will the next {num_departures} ferries to {arrival_city} be
* how late will the next ferry to {arrival_city} be
* when do you think the next ferry to {arrival_city} will leave
* make a prediction about the next ferry to {arrival_city}
* how late will the next boat to {arrival_city} be
* when do you think the next boat to {arrival_city} will leave
* make a prediction about the next boat to {arrival_city}

Where `{num_departures}` has a slot type of AMAZON.NUMBER and `{arrival_city}` has a slot type of AMAZON.AdministrativeArea.