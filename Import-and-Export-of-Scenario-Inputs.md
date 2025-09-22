The app can export all scenario inputs to a CSV file and import them back later. This makes it easy to share or restore configurations (Scenarios).

## Export

When you export, a file named `input_values.csv` is created.  
Each row represents one input for one model, with the following columns:  
```
Model, Input Id, VarName, Value
```

**Example**
```
Model 1, dc, Target Percentage for Diet Change, 30
Model 1, gds, Global Diet Scenario Switch, 0
...
Model 2, dc, Target Percentage for Diet Change, 20
...
```

- **Model**: “Model 1” or “Model 2”.
- **Input Id**: Stable internal identifier.
- **VarName**: Variable name from the spec (e.g., “Global Diet Scenario Switch”). // This is **unique** for each input, according to SDEverywhere
- **Value**: The current value for that input.

## Import

On import, each CSV row is applied as follows:

1. Read `Model` to choose the target scenario (Model 1 or Model 2).
2. Search and find the corresponding input **by `VarName`**.
3. Set the input’s value to `Value`.

(!) This design is **order-agnostic**: the import does not depend on the order of inputs in `inputs.csv` or in the exported file.

> Note: Using `VarName` for matching means renamed or removed varNames will affect import behavior (see cases below).

## Edge Cases

### 1) CSV references a varName that no longer exists
**Situation:** Importing from an older `input_values.csv` that includes a `VarName` missing from the current `inputs.csv`.

**Behavior:** The row is skipped and a warning is logged.  
<img width="400" alt="image" src="https://github.com/user-attachments/assets/f076d8b5-90b7-450e-be7b-d49de63a6211" />


### 2) CSV doesn’t include a varName that now exists
**Situation:** Importing from an older `input_values.csv` that lacks a `VarName` now present in the current `inputs.csv`.

**Behavior:** That input is not changed during import and therefore **stays at its default value**.  
<img width="300" alt="image" src="https://github.com/user-attachments/assets/c970807a-1d86-4cb8-81c4-a0f75bf0210d" />

<img height="71" alt="image" src="https://github.com/user-attachments/assets/49ea9ffb-dfaa-4552-8e78-e1d083a9dfb2" />


