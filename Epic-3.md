# Phase 2 -- Finding Centers with Largest Improvement

Input Requirements:

* candidate_locations.csv 
  * Columns: candidateId, candidateLng, candidateLat
  * Need to create this (can just use a Jupyter notebook prolly)
  * Could just use the zip-codes we have or could use H3 cells to adjust number of candidate regions

* baseline.csv
  * Columns: zip, demandRegionLat, demandRegionLng, distanceFromNearestCenter, demandScore, nearestCenterCode
  * This is the output from Phase 1


Spark Steps:
1. Read candidate_center.csv  into candidateLocationsDf. Read baseline.csv into baselineDf
2. Take Cartesian Product of candidateLocationsDf and baselineDf
    * Columns: zip, demandRegionLat, demandRegionLng, distanceFromNearestCenter, demandScore, nearestCenterCode, candidateID, candidateLng, candidateLat
    * Number Rows = number of zip codes x number of candidate locations
3. Calculate distance between demandRegion coordinate and candidateLocation coordinate for each row
    * Add this as a distanceToCandidateColumn
    * Use the already created DistanceCalculatorUDF (see Baseline class for example)
4. Then, get the improvement for each row
    * This is equal to the max(0, distanceFromNearestCenter - distanceToCandidateColumn)
    * This should be aliased as a new column called improvement
5. Get weighted improvement
    * Multiply the improvement column by the demandScore column
    * Alias as a new column called weightedImprovement
6. Group By the candidateID and aggregate by summing the weightedImprovement column for each group. 
    * Alias this as the totalImprovement column
    * This will give us a new DF (lets call it improvementDf) with columns candidateID and totalImprovement
    * The best center will be the row of this DF with maximum value for totalImprovement
    * I think it's probably enough to just write the csv with this row. (candidateID and totalImprovement)
    * We can later use the candidateID to join with the candidateCoordinates to find coordinates of best location

Unrelated to this epic but one thing we could do is pass in data frames (already of a specific schema instead of Row type to the Baseline  and Optimizer class. So it's no longer those classes responsibility to read the df's. Instead we have the controller pass them in. Perhaps another utility class is responsible for  reading  in  the csv's into the appropriate schema.)

   

