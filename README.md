# Review Analyser
ISY503 Intelligent Systems — Assessment 3, Group 4

Classifies Amazon Electronics reviews using Logistic Regression, BiLSTM and a TF-IDF Dense Neural Network.

## Run
Upload `notebooks/00_Complete_Project.ipynb` to Google Colab and run the cells in order. The dataset is downloaded from the assessment-provided JHU source. Run the final export cell separately to download the trained models and generated results. Separate notebooks are sections of the same project and require the preceding sections' generated files in the same runtime.

## Recorded results
1,965 unique reviews; train 1,375, validation 295, test 295. The selected TF-IDF Dense model achieved 85.08% validation accuracy, 82.37% previously examined test accuracy and 83.23% test F1. All three models classified 10 of 14 labelled regression examples correctly. Three invalid-input checks passed. Figures and rounded metrics are extracted from the supplied notebook, not from a new run.

## Limitations and verification
The test split and challenge examples were examined previously. Fresh independent testing and human label audit remain pending. The Gradio warning textbox was restored and the name standardised after the recorded run; the obsolete launch output was removed. Verify the corrected application in a fresh runtime. Latest BiLSTM test accuracy: 74.24%. Fresh independent review file was not supplied in the recorded execution. Model scores are not calibrated confidence. Avoid personal information in demo inputs.

