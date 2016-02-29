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
```