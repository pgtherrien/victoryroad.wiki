## Checklist

When a user registers with the app, an entry is created within the checklists database table. Within this entry there are three arrays:

1. `lucky`
2. `shiny`
3. `unified`

Each of these arrays contains the numbers for Pokémon that that user has marked as caught in the related checklist. Whenever a user marks a Pokémon as caught in their lucky or shiny checklist, their unified checklist is updated to contain said Pokémon as well. Regardless of the checklist type, at the top of the page a progression bar with percentage will visualize a user's progression in the checklist.

Whenever a user visits the checklist page, by default they will first arrive at the unified checklist. There should be a minimal toggle feature between the three checklists. 

For any checklist type, Pokémon will be rendered as cards that can be clicked to be marked as caught. There should also be an interaction whereas a user can open the Pokémon in the side panel.

There are unique differences for the separate checklist types when they are rendered:

#### Lucky

* Only the Pokémon that can be traded are a part of this checklist
* When Pokémon are marked as caught, the background of the card should have the lucky effect
* **TRACKING IS DISABLED FOR THIS CHECKLIST**

#### Shiny

* Only the Pokémon that can be shiny are a part of this checklist
* All the sprites on this checklist are the shiny sprites
* Users will be able to begin tracking a shiny Pokémon

#### Unified

* All available Pokémon in the Pokédex
* When a Pokémon is marked as caught in the user's shiny checklist, the sprite should be shiny
* When a Pokémon is marked as caught in the user's lucky checklist, the background of the card should have the lucky effect
* **TRACKING IS DISABLED FOR THIS CHECKLIST**

### Filters

Each checklist should also have filters available:

* Generation (represented through icons for each generation)
* Search (name / number; represented through a search bar)
* Tags (Legendary, Mythic, Regional; represented through a search bar)