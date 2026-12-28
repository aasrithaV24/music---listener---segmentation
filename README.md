# Music Listener Segmentation Using Streaming Patterns

## Project Overview
This project analyses music streaming behaviour and segments users based on their listening patterns using time-based analysis and machine learning techniques.

The objective is to identify different listener personas and understand how listening behaviour varies throughout the day.

## Objectives
- Analyse user listening behaviour.
- Perform time-based segmentation.
- Identify listener personas using clustering.
- Generate insights to improve personalised music recommendations.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Principal Component Analysis (PCA)
- K-Means Clustering

## Methodology

1. Data preprocessing and handling missing values.
2. Timestamp conversion and time-based feature extraction.
3. Feature engineering and normalisation.
4. K-Means clustering for user segmentation.
5. PCA for dimensionality reduction and visualisation.
6. Analysis of the identified listener segments.

## Listener Segments Identified

- **Heavy Engagers:** High listening frequency, long listening duration and low skip rate.
- **Casual Listeners:** Moderate listening activity.
- **High-Skip Users:** High skip rate and shorter listening duration.
- **Night Owls:** Higher listening activity during late-night hours.

## Time-Based Analysis

Listening activity is divided into four periods:

- Morning: 6 AM – 12 PM
- Afternoon: 12 PM – 5 PM
- Evening: 5 PM – 9 PM
- Night: 9 PM – 6 AM

## Results
Four distinct listener segments were identified using K-Means clustering. Time-based analysis helped identify variations in listening behaviour across different periods of the day.

PCA was used for dimensionality reduction and visualisation, retaining approximately 85% of the variance as reported in the project analysis.

## Future Improvements
- Incorporate audio features.
- Include demographic information.
- Explore advanced clustering techniques.

## Project Report
Refer to `project_report.pdf` for the detailed project documentation.

## Authors
- Aasritha Veeragandham
- Aishwarya Bhisetti
