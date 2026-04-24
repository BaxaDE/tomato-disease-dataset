##Tomato Disease Dataset
Description
This dataset is designed for supervised machine learning tasks related to the classification of tomato plant disease severity. It includes image data and corresponding feature data stored in XLSX format.
Dataset Structure
0%/
0.1%-10%/
11%-25%/
26%-50%/
51%+/
datasets.xlsx
Classes
The dataset is divided into five classes based on disease severity:
0% (Healthy)
0.1% – 10% (Low infection)
11% – 25% (Mild infection)
26% – 50% (Moderate infection)
51%+ (Severe infection)
Data Description
Images: Tomato leaf images categorized by disease severity
datasets.xlsx: Contains extracted features and corresponding labels
Features (XLSX)
The dataset includes numerical features such as:
Contrast
Number of contours
Mean contour area
Standard deviation of contour area
Perimeter features
Fractal dimension
Area-to-perimeter ratio
Purpose
This dataset can be used for:
Image classification
Disease severity estimation
Machine learning and deep learning research
Agricultural monitoring systems
Applications
Precision agriculture
Automated plant disease detection
AI-based crop health monitoring
Usage Example
import pandas as pd
df = pd.read_excel("datasets.xlsx")
print(df.head())
Note
This dataset does not include predefined train/test splits. Users should split the data according to their experimental setup.
License
This project is licensed under the MIT License.
Author
Baxodir Achilov
2026##
