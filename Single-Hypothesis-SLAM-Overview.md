# Single Hypothesis Laser-scan-based SLAM Overview

**NB**: based on https://github.com/OSLL/slam-constructor/commit/415f6ace946ca14aad4e4af771b3cb92b586fd62

![](https://github.com/OSLL/slam-constructor/blob/master/docs/1h-SLAM.png)

* the red dotted line - control flow
* black dashed lines - data "reads"
* black straight lines - data "writes"

## Components Overview

### Description Template

**[base class name]** - [responsibility] ([parameter name in configs])
* [subclass name] ([parameter value, unavailable means the component is not configurable])

### Available Components

**OccupancyMap** - holds information about environment occupancy (non-available, SLAM-specific)

**GridCell** - an occupancy model of a nondividable area (slam/cell/type)
* BaseTinyCell (base)
* AvgTinyCell (avg)
* VinyDSCell (_unavailable_)
* GmappingBaseCell (_unavailable_)

**GridScanMatcher** - performs pose correction via scan matching (slam/scmtch/type)
* MonteCarloScanMatcher (MC)
* HillClimbingScanMatcher (HC)
* BruteForceScanMatcher (_unavailable_)
* BruteForceMultiResolutionScanMatcher (_unavailable_)

**ScanProbabilityEstimator** - estimates how well a given scan fits the map at a given robot pose (slam/scmtch/spe/type)
* WeightedMeanPointProbabilitySPE (wmpp)

**OccupancyObservationPE** - estimates how well an observation at a given point matches already available ones (slam/scmtch/oope/type)
* ObstacleBasedOccupancyObservationPE (obstacle)
* MaxOccupancyObservationPE (max)
* MeanOccupancyObservationPE (mean)
* OverlapWeightedOccupancyObservationPE (overlap)

**ScanPointWeighting** - estimates importance of an observation provided by a scan point (slam/scmtch/spe/wmpp/weighting/type)
* EvenSPW (even)
* VinySlamSPW (viny)
* AngleHistogramReciprocalSPW (ahr)

**GridMapScanAdder** - adds scan-based occupancy information to the map (_unavailable_)
* WallDistanceBlurringScanAdder (_unavailable_)

**CellOccupancyEstimator** - converts a scan point observation to occupancy that is about to be stored (slam/occupancy_estimator/type)
* ConstOccupancyEstimator (const)
* AreaOccupancyEstimator (area)