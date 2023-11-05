# mapConfigs.json
Contains all the data which defines each map.
The Profiler will scan this data and complain about any invalid data it finds. (If that invalid data is important. Sometimes it won't complain about minor things.)

## Outline of mapConfigs.json
Stored as an array of lists, each of which stores data on each map:

- **id** (string) <br>
A unique identifier for the map, usually its name

- **difficulty** (string) <br>
The maps chosen difficulty ("Easy", "Medium", "Hard", etc)

- **paths** (array[path]) <br>
An array of strings indicating which GML paths to use

- **bounty** (array[bounties]) <br>
An array of possible bounty selections, specified as a list with properties: {
	- **name** (string) <br>
	The name of the bounty bloon
	- **roundInserts** (list{rounds}) <br>
	A list of rounds, each of which contain which bounty bloon to spawn at that round. (e.g. `"roundInserts": {30: ["BullyT1"]}`)