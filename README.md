# econ5200-lab17-classification

# Classification: Ranking Is Not Calibration

## Objective
I wanted to show that a model can rank borrowers well and still give probabilities that are wrong, and that the two properties need to be measured and fixed separately.

## Methodology
- I simulated 8,000 loans from a default model where I knew the true default probabilities.
- I fitted a logistic regression and a random forest and compared their AUCs.
- I checked the range of the forest's predicted probabilities.
- I grew the forest again on a balanced sample and compared its mean predicted default rate to the true default rate.
- I fitted Platt scaling on held-out rows and measured the Brier score and AUC on separate evaluation rows.
- I priced the miscalibration with a decision cost where a missed default costs 8 times a false alarm, and compared the cost per 1,000 decisions before and after the repair.
- I wrote my own expected calibration error function and used it on the raw and Platt-scaled predictions.
- I packaged a module that reports discrimination and calibration as separate results.

## Key Findings
- The logistic regression and random forest had AUCs of 0.8389 and 0.8232, but the forest's predictions never went above 0.735.
- The forest grown on a balanced sample had an AUC of 0.8249. Its mean predicted default rate was 38.8%. against a true rate of 13.3%.
- Platt scaling lowered the Brier score on the evaluation rows from 0.1710 to 0.0930. The AUC did not change.
- With a missed default costing 8 times a false alarm, the cost was 791.7 against 508.3 per 1,000 decisions.
- My expected calibration error was 0.2613 on the raw predictions and 0.0242 after Platt scaling.
- A model's AUC says nothing about whether its probabilities can be trusted, so I report the two separately.
