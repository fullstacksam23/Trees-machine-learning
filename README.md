# Decision Trees and Random Forests Project

This project demonstrates how to inspect a tabular dataset, preprocess it, and compare `DecisionTreeClassifier` and `RandomForestClassifier` using Scikit-learn.

## Files

- `tree_models_project.py`: end-to-end analysis script
- `heart.csv`: dataset used in the current workspace
- `outputs/`: generated plots, metrics, and markdown summary

## Run

```powershell
python tree_models_project.py --dataset heart.csv
```

If the target column cannot be inferred automatically, provide it explicitly:

```powershell
python tree_models_project.py --dataset your_data.csv --target target_column_name
```

## What Gets Generated

- Dataset inspection summary
- EDA plots
- Decision Tree metrics and confusion matrix
- Decision Tree visualizations with `plot_tree`
- Graphviz DOT export
- Overfitting analysis plots
- Random Forest metrics and comparison table
- Feature importance plots
- 5-fold stratified cross-validation summary
- Final markdown report

## Notes

- Feature scaling is intentionally skipped because tree-based models are not sensitive to feature magnitudes in the same way distance-based models are.
- If the Graphviz system executable `dot` is not installed, the script still exports the `.dot` file and saves the Matplotlib-based tree figures.
