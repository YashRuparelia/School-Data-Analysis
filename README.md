# School Data Analysis

## Project Overview
The **School Data Analysis** project aims to analyze standardized test performance data across various schools to assist the school board in making informed decisions regarding budget prioritization. The dataset includes performance metrics from multiple schools, and the analysis focuses on understanding trends and variations in performance, school type, grade levels, and school sizes.

This project was developed using **Python 3.7**, with the primary tools being **Jupyter Notebook**, **Pandas**, and **NumPy**. All data has been treated with strict confidentiality in compliance with FERPA regulations.

## Key Objectives
- Analyze performance trends across different schools.
- Evaluate how factors such as school size, school type, and grade level influence performance.
- Provide insights to help school boards prioritize budget allocation based on performance data.

## Data Handling
The data has been processed and cleaned using Python libraries such as Pandas. Missing values were handled by replacing specific data points with NaN values to ensure consistency and avoid skewed results.

## Key Findings

### District Summary
Removing the ninth-grade data from Thomas High School had a negligible impact on district-wide performance metrics. The scores only changed by a small fraction (in tenths of a percent), showing that the ninth-grade data did not significantly affect the overall district results.

### School Summary
- The scores before and after the adjustment for Thomas High School remained almost identical, with only minor variations observed in the overall performance.
- The school summary results showed minimal changes after removing the ninth-grade data.

### Performance by Grade
- Replacing the ninth-grade data with NaN had little effect on the performance trends across other grades. The remaining data stayed consistent, highlighting that the other grades' performance wasn't impacted by the absence of the ninth-grade data.

### Performance by School Type
- The analysis showed very slight changes in performance metrics between district and charter schools, with the overall effect being only a few hundredths of a percent. The data indicates that other factors might play a more significant role in school performance.

### Performance by School Size
- The impact of school size on performance metrics was minimal. Whether a school was large or small, the performance trends remained relatively unchanged, suggesting that other variables such as teaching quality or resources may be more influential in determining school success.

## Tools and Technologies
- **Programming Language**: Python 3.7
- **Libraries**: Pandas, NumPy
- **Development Environment**: Jupyter Notebook
- **Data Formats**: CSV files for data storage and manipulation

## Conclusion
The analysis provides valuable insights into the performance trends of schools within the district, with minimal impact on the overall metrics after adjusting the ninth-grade data. The results show that other factors, such as grade levels and school type, have a more significant impact on school performance, offering the school board valuable information for budget prioritization.
