# Source
Data was sourced from [Captain Coaster](https://captaincoaster.com/en/). Roller coaster statistics are generally made public for marketing purposes, so reliable data is easy to find and compile.

The site has over 2,000 different coasters in its database, and over 900,000 user ratings for rides, giving us a large sample of data to work with.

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

# Target Data
There are two forms of target data in the dataset
### 1. Rating system
Standard 5-star rating system a user can assign to each coaster
### 2. Duel score
A user is presented with a random pair of coasters on the site and asked to choose which one is better. Duel score for a coaster is the percentage of these "duels" that it has won

# Preprocessing
## Missing values
A large number of rides (~35%) in the original database had missing values in one of the features. For the vast majority of the rides with missing values, three "critical" features were typically missing: height, top speed, and length. Since these values are crucial for the specifications of a new ride, we decided to remove all rides with missing values from our processed dataset, leaving us with 1,331 remaining rides. We felt that this was still an adequate sample for our modeling, so we proceeded with our data processing from there.

## Numeric Conversions
To be able to use all features in the models, we had to convert the categorical features into numerical features. These conversion were done using varying strategies.

### Type
Simple boolean conversion:
* 0 - Wooden coaster
* 1 - Steel coaster
* 0.5 - Hybrid coaster (steel with wooden supports)

### Launch
Converted into a boolean based on whether the coaster is a launch or a lift hill:
* 0 - Uses a lift hill (chain or cable)
* 1 - Uses a launch (magnetic, hydraulic, gravity, etc.)

### Restraint
Converted into a integer based on the level of restriction that the restraint has:
* 0 - Very little restriction (nothing/seat belt)
* 1 - Some restriction (lap bars)
* 2 - High restriction (over the shoulder restraints)

### Manufacturer
To get a value for manufacturer, a table counting how many times each manufacturer appears in the dataset was computed and sorted. Integers were then applied to the manufacturers in this order. This transformed features gives a metric on how "popular" a certain manufacturer is, with low numbers being very common roller coaster manufacturers (e.g. Vekoma, Intamin, etc.), and large numbers being unpopular manufacturers.

### Train
Train style was converted using the same method as manufacturer, creating a new feature that ranks the "popularity" of a train style.

# Potential issues
## Missing features
One feature that could have helped in the analysis is data about the cost of each coaster. However, there is very little publicly available data for ride costs, and less than 10% of the rides in our database had it listed. Ultimately, we decided against using a feature with this little data in our models.

## Potential leakage
One possible issue could be leakage when it comes to ride clones. There are certain ride models that are cloned quite often (e.g. Vekoma Boomerang with >50 installations). These cloned rides count as separate entries in the database, and could be seen as leakage if they appear in both the train and test sets. However, this is likely not an issue, because even if the rides have the same design there will often be some manufacturing differences when they are actually built, justifying separate ratings for them.

## Potentially Unrepresentative Sample
The users who rate roller coasters on Captain Coaster may not be representative of the visitors who drive a coaster's popularity and a park's attendance. Reviewers on enthusiast platforms tend to be frequent riders who prefer intense rides, while a large share of a park's actual visitors (families with young children in particular) rarely write reviews and are often too short to ride the coasters most valued by enthusiasts. Family and junior coasters may therefore matter far more to a park's attendance and revenue than their scores suggest. Our models should be read as predicting enthusiast opinion, not popularity, ridership, or commercial value, and the relationships they learn (e.g., between height or speed and score) may partly reflect who the reviewers are rather than broad appeal.