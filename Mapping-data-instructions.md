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
#### Steps
- OLMap knows how to create walkpath or steps, and connect it to nearest road in short radius.
- More complex configurations of steps, ramps and common steps for many entrances need to be drawn in OSM. Automation is only good for most usual case of single door next to walkway.
- Check that the direction in OSM is correct, especially if the steo are already in OSM.

### Gates, garages and possible building passage
#### Things to check
- There is a fine line between gate and garage entrance door. **what is the criteria for these?**
- is the gate type correct?
- does the gate link to OSM gate?
- if there is a building passage, is it for vehicles or pedestrians?
- if the passage is the primary route to staircase entrances, it is important that it is modeled to OSM
- building passage is marked as service road, structure: tunnel, type: building_passage, or tunnel=building_passage in tags
- check that the level for street level building passage is 0. This is has been many times wrong in OSM. Usually it is -1, which means underground. 

### Infoboards
- These images are handy when marking the door letters later on.
- Infoboards need to be manually inserted in OSM. There is no automation in OLMap now (5/2022).

### Walls, fences etc.
Since OLMap has automatic generation for path to the door, it is good to have walls, fences and other obstacles marked, so that the paths won't be created to impossible places.

### Workplaces
- Workplaces can be created as separate points, or to the same point as entrance to the workplace. If there are multiple entrances in a large area, it might be clearer to have separate point for the workplace. In Openstreetmap they are separate points anyway.
- type is necessary. Not all types found from OSM are in OLMap, but choose the most relevant.
- Before adding workplace to OSM, check from OSM if the workplace has already been created.  many workplaces have been created or modified in OSM by other actors than OLMap users. 
- If the workplace information in OSM is in format not supported by OLMap, but not blatantly wrong, it is better to keep the data in OSM untouched and just try to get good enough version to OLMap.
- Check that the level is correct. Level 0 is ground level. Usual mistake is that ground level is marked as 1.
- opening_hours format is Dd-Dd hh:mm-hh:mm, Dd hh:mm-hh:mm. Example: Mo-Fr 10:00-20:00, Sa 10:00-18:00

# Tags
## addr:street & addr:housenumber
* are street address and housenumber needed?

## keypads:
* description = with keycode **or**
* door:keypad = yes  
[example Luotsikatu 16](https://app.olmap.org/#/Notes/10972/)

**Johan**: door:keypad is not officially part of the OSM data model; it doesn't have a wiki page or proposal. OTOH, it documents the feature exactly, which the description tag obviously doesn't. Worth considering.

Added to the LoSaDa Trello board.

<https://taginfo.openstreetmap.org/keys/door%3Akeypad#overview>