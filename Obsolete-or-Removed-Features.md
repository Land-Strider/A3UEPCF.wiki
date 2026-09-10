Here we'll try to keep a list of features this extender no longer needs to have for various reasons, to keep some history for future reference.

<hr>

### Obsolete features that were implemented in the base AU mod at some point:

**Persistent Build Box Saving:**
-   Persistently save constructions from the Build Box anywhere on the map, not just near bases or mission areas. This helps small teams fortify frequently contested locations like convoy ambush spots without repetitive setup.
    - Implemented in AU version 11.8.5.

**Enemy Unconscious Chance:** 
-   Added a new parameter to set the chance for enemy units to become unconscious instead of dead. 
-   Head shots are more likely to cause immediate death when the base chance is below 100%.
    - Implemented as a simpler (no head shot difference) but a much more performant and also for friendly units feature in AU version 11.8.5.

**Factory/Resource Rebuilding:** 
-   Reconstruct destroyed rebel factories and resources for a flat cost of 5,000 money units using the "Rebuild Assets" button in the Commander Menu (`Y` > Commander > HQ Tab). You no longer have to wait for the enemy to retake the location before you can rebuild.
    - [Merged into AU on version 11.8.5](https://github.com/Antistasi-Ultimate-Community/A3-Antistasi-Ultimate/pull/654) and now maintained by the AU developers.<

**Town Names on Markers:** 
-   A parameter option to append the nearest town's name to map markers (e.g., "AAF Outpost" becomes "AAF Neochori Outpost"). This also updates related text, like convoy descriptions, for better clarity.
    - AU's map marker cards system introduced in v12 makes this feature obsolete. However, convoy task descriptions will still use the nearest town name appending.

**Shorter Emplacement Names:** 
-   An optional feature to shorten emplacement map markers to a simple icon and text (e.g., "Roadblock", "OP", "AA"). This helps reduce map clutter, especially when combined with the town names feature.
    - AU's map marker cards system introduced in v12 makes this feature obsolete.