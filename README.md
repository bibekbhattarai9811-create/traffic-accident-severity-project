# Traffic Accident Severity Prediction

Can weather and road features predict how severe a US traffic accident is?

## Data
The US Accidents dataset (`US_Accidents_March23.csv`). The notebook reads it in chunks and works with a
150,000-record sample. The file is not included here.

## Method
- Predictors: weather, temperature, humidity, pressure, visibility, wind, precipitation, day or night, and
  road features such as junctions, crossings and traffic signals.
- Time, location, distance and description fields are left out of the models to avoid leaking the answer.
- Logistic regression as the baseline, then a random forest. 80/20 stratified split.

## Results
| Model | Accuracy | Weighted F1 |
|---|---|---|
| Always guessing Severity 2 (57.6% of the sample) | about 0.58 | |
| Logistic regression | 0.620 | 0.613 |
| Random forest | 0.638 | 0.636 |

## What I take from it
- Both models beat guessing the most common class by only a few points.
- Severity 1 and 4 are rare, and both models struggled with them.
- Removing leaky fields made the test more honest, even though scores are modest.
- The data is observational, so these results do not show causes.

## Run it
Open `Code_Final.ipynb` and put the CSV in the same folder. Needs numpy, pandas, seaborn, matplotlib and
scikit-learn.
