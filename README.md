# Plant-soil-moisture-readings
**Data flow:** Inject (25, 45, 75) → Function → gauge, and Switch → status text.
 
**Threshold:** if moisture is below 30%, the status is "Water Needed". If it is 30% or more, the status is "Soil Moist".
 
| Input | Expected status |
| --- | --- |
| 25 | Water Needed |
| 45 | Soil Moist |
| 75 | Soil Moist |