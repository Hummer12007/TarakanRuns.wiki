```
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