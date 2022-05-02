## Use cases
### Entrance to workplace
Probably most common case.
#### Things to check (in verification)
- is the entrance linked to correct entrance in OSM?
- is location correct? especially in relation to neighbouring elements.
- are the stairs added? and do the stairs run to right direction in OSM? (the direction of the arrow is up or down marked to OSM)
- is there a workplace there and is it linked?
- is the entrance type correct? (eg. workplace vs. staircase)
- is the entrance connected to street in OSM with stairs, walkpath eg.?
- check that the entrance letter is included!
- remember difference with 3A and 3a A. [[https://www.kuntaliitto.fi]]
- OSM does not need the street name or number for the entrance. Those are, by default, included in the building itself. Entrance letter is needed though.
### Gates and possible building passage
#### Things to check
- is the gate type correct?
- does the gate link to OSM port?
- if there is a building passage, is it for vehicles or pedestrians?
- if the passage is the primary route to staircase entrances, it is important that it is modeled to OSM
- building passage is marked as service road, structure: tunnel, type: building_passage, or tunnel=building_passage in tags
### Infoboards
These images are handy when marking the door letters later on.
### Walls, fences etc.
Since OLMap has automatic generation for path to the door, it is good to have walls, fences and other obstacles marked, so that the paths won't be created to impossible places.
### Workplaces
- is the level correct? Level 0 is ground level. Usual mistake is that ground level is marked as 1.
# Tags
## keypads:
* description = with keycode **or**
* door:keypad = yes  
[example Luotsikatu 16](https://app.olmap.org/#/Notes/10972/)

**Johan**: door:keypad is not officially part of the OSM data model; it doesn't have a wiki page or proposal. OTOH, it documents the feature exactly, which the description tag obviously doesn't. Worth considering.

Added to the LoSaDa Trello board.

<https://taginfo.openstreetmap.org/keys/door%3Akeypad#overview>