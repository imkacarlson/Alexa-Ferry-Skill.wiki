Within the Alexa Skills Kit I created four intents. Here is information on each of them.

## `Track_Ferry` intent 
This intent is directed to the `get_track_ferry_response()` method in the ferry-skill lambda function. This is where the predictions from the model are read back out to the user.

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

## `Next_Ferry` intent
This intent is directed to the  `get_next_ferry_response()` method in the ferry-skill lambda function. It returns information about when the next departure(s) are, depending on how many the user asks for. _Note that this does not work if the user asks for a departure that runs into a new schedule (i.e. Asks for the next 10 departures right as the summer schedule is ending and the fall schedule is different). This case would need to be handled._

These are the utterances I made for this intent:
* when are the next {num_departures} boats to {arrival_city}
* when are the next {num_departures} ferries to {arrival_city}
* when are the next ferries to {arrival_city}
* when is the next boat to {arrival_city}
* when is the next ferry to {arrival_city}

Where `{num_departures}` has a slot type of AMAZON.NUMBER and `{arrival_city}` has a slot type of AMAZON.AdministrativeArea.

## `Four_Hour_Trend` intent
This intent is directed to the `get_four_hour_trend_response()` method in the ferry-skill lambda function. It averages out the predictions the model makes over the next four hours and returns that information.

These are the utterances I made for this intent:
* how are things looking over the next few hours
* over the next few hours how late will the boat be
* over the next few hours how late will the ferry be
* what is the future trend of the boat
* what is the future trend of the ferry
* on average how late will the boat be over the next few hours
* on average how late will the ferry be over the next few hours

## `Bainbridge_Terminal_Status` intent
This intent is directed to the `get_bainbridge_terminal_status_response()` method in the ferry-skill lambda function. It returns information about where the ferry is now in relation to the Bainbridge terminal using the WSF Vessels API.

These are the utterances I made for this intent:
* Bainbridge terminal status update
* what is happening at the bainbridge dock
* give me a bainbridge status update thanks
* give me a bainbridge status update please
* give me a bainbridge status update
* bainbridge status update
* what is the status of the bainbridge terminal