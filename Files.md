```
teams/
--$teamname.json
{
	"id" : "team",
	"tarakans": [
		{"name":"t1_tar1"},...
	]
}

tracks.json
{
	[
		{
		"id":val,
		"lanes":8,
		"quota":3
		},...
	]
}

races/
day$i.json
{
	[
		{
			"id": "dayi_racej",
			"track": "st_track1",
			"racers": [{"team":"team insert", name":"tarak"},...]
		}
	]
}

broker.json
{
	"clients":[
		{
			"id": "name",
			//TODO: computer or player
			"balance": 1000.0
		},...
	],
	"bets":[
		{
			"race": "race_id",
			"tarakan": "tarakan_id"
			"client": "client_id"
			"amount": 100.0
		},..
	]
}

state.json
{
	"day": 2
}













         A----S--T
        /|    |
       / |    T
 T----T  |
      |  |
      T  |
         |
       C-B-C
         |
         C
Team -> Administration:
request timetable
send participants
request info about trac
(request results?)

Adminstration -> Team
request roster

Administration -> Stadium
run races
request track info

Broker -> Administration
request timetable
request results
(proxy) request rosters
(proxy) request track info

Client -> Broker
request balance
bet
request timetable
request results
request rosters
request trackinfo
ready
{
	"request" : "bet",
	"data" : {
		"bets": [
			{"race": "race_id", "racer": "name", "amount": 100.0}
		]
			}
}
{
	"request" : "bet",
	"response"/"status" : "OK"
	data: {
		..
	}
}
```