# Epic 2

## Cleanup from previous tasks
* File organization and structure -- I think this looks good.
* DemandRegion.csv -- I accidentally wrote the index to the csv. Add task to fix this (super easy fix just change last line)
* Do we want to do some sort of normalization with the demand score? Discuss what this should represent.

## Ideation

### Phase 1: Calculating our Baseline Delivery Time
### Phase 1A:
* Goal: Produce a CSV with the following columns and one row for every demand region (zip-code):
  > lat, long, time_from_nearest_dist_center, demand_score
    * Here time_from_nearest_dist_center is evaluated using our custom travel_time(pointA, pointB) function
    * It should be calculated in a distributed manner I think? Approx n_zipcodes * n_fullfilment centers computations

### Phase 1B:
* Utilize the CSV product of Phase 1A and sum time_from_nearest_dist_center * demand_score for each demand region
  * This isn't really that computationally heavy actually
  * This provides our baseline total delivery time estimate


## Questions we need to answer in 11/25 Planning
* How will we approximate travel distance between two coordinate points
  * That is, how do we implement travel_time(pointA, pointB) function
  * Needs to be fast during runtime as this will have to be done every iteration (querying an API is out I think?)
  * Training an ML model? Is this devoting resources to the wrong thing. 

## General (unwarranted?) fears
* Is this computationally heavy enough to warrant distributed?
  * Doing operations on the dataframe with 30k zip code entries is nearly instant on single machine
* Is there anything to add to make this more computationally expensive? Or do we rely on our next Phase (where we add new fulfillment centers and see what happens) to be the real computationally expensive bit.