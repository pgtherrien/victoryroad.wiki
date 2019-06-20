## Database Structure
Checklists Table
````
{
	uuid: {
		lucky: ["001_00"],
		shiny: ["001_00"],
		tracking: [uuid, uuid, uuid],
		unified: ["001_00"],		
		user: token
	}
}
````
Events Table
````
{
	uuid: {
		backgroundImage: "https://pokemongolive.com/img/posts/globalchallenge2019logo.jpg",
                bonuses: "[{'type': 'candy', 'text': '2x Catch Candy'},{'type': 'egg', 'text': '1/2 Egg Distance'}]",
                counters: "{}",
		endDate: June 25, 2019 at 4:00:00 PM UTC-4,
		eventImage: "images/misc/rare_candy.png",
                features: "['Encounter more rock type Pokemon, including ...']",
                fieldResearch: "[{'reward': 'path_to_image', 'task': 'Make 1 Excellent Throw'}]",
		link: "https://pokemongolive.com/en/post/globalchallenge2019/",
                shinies: "['025', '026']",
		startDate: July 9, 2019 at 4:00:00 PM UTC-4,
		summary: "blahblahblah",
		title: "Candela's XP Research Reward"
	}
}
````
Pokedex Table
````
{
	"133_00": {
		generation: 1,
		name: "Eevee",
		shiny: true,
		tags: ["Mythic", "Legendary", "Regional"],
		type: ["normal"]
	}
}
````
Pokemon Table
````
{
	uuid: {
		caught: true,
		cp: 933,
		hatched: false,
		hp: 118,
		iv_attack: 15,
		iv_defense: 15,
		iv_hp: 15,
		level: 31,
		lucky: false,
		shiny: false,
		traded: false
	}
}
````
Tracking Table
````
{
	uuid: {
		caught: true,
		dateStarted: timestamp,
		dateCaught: timestamp,
		initialEncounters: 10,
		"pokedex": "001",
		"pokemon": uuid,
		totalEncounters: 77
	}
}
````
Types Table
````
{
	"dragon": {
		"0%": ["fairy"],
		"50%": ["steel"],
		"200%": ["dragon"],
		name: "Dragon",
	}
}
````
Users Table
````
{
	token: {
		email: "test@gmail.com"
	}
}
````
