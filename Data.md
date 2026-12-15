# Source
Data was sourced from [Captain Coaster](https://captaincoaster.com/en/)

# Features
Features included in the raw data are
|Feature    | Type | Notes |
| -------- | ------- | ------- | 
| Height    | Numeric | Measured in feet   |
| Top Speed | Numeric | Measured in miles per hour     |
| Length    | Numeric | Length of the track, measured in feet    |
| Inversions | Numeric | Number of times the coaster goes upside-down |
| Type | Categorical | Whether the ride is wooden or steel |
| Train | Categorical | Type of train that is used (sit-down, stand up, inverted, etc.) |
| Launch | Categorical | Way the ride is propelled (lift hill, magnetic launch, etc.) |
| Restraint | Categorical | Style of restraints used on the ride |
| Manufacturer | Categorical | Manufacturer of the ride |

# Preprocessing
## Missing values


## Numeric Conversions
To be able to use all features in the models, we had to convert the categorical features into numerical features. These conversion were done using varying strategies.

### Type
Simple boolean conversion, Wooden -> 0, Steel -> 1, (Hybrid -> 0.5)

### Launch
Converted into a boolean based on whether the coaster is a launch or a lift hill, 0 if it uses a lift hill, 1 if it uses a launch

### Restraint
Converted into a integer based on the level of restriction that the restraint has
* 0 - Very little restriction (nothing/seat belt)
* 1 - Some restriction (lap bars)
* 2 - High restriction (over the shoulder restraints)

### Manufacturer
To get a value for manufacturer, a table counting how many times each manufacturer appears in the dataset was computed and sorted. Integers were then applied to the manufacturers in this order. This transformed features gives a metric on how "popular" a certain manufacturer is, with low numbers being very common roller coaster manufacturers (Vekoma, Intamin, etc.), and large numbers being unpopular manufacturers.

### Train
Train style was converted using the same method as manufacturer, creating a new feature that ranks the "popularity" of a train style

# Potential issues
## Missing features