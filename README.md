Step 1: Load the Dataset

Drag and drop the "File" widget onto the canvas.

Use the Browse button in the "File" widget to load your Titanic dataset (or any dataset).

Step 2: Connect Widgets for Data Viewing

Connect the "File" widget to the "Data Table" widget.

Drag and drop a "Data Table" widget.

Use it to inspect your raw dataset.

Step 3: Data Preprocessing

Drag and drop another "Data Table" widget.

Connect it to the "File" widget.

Check for missing values or outliers and clean your data accordingly.

Step 4: Encode Categorical Variables

Drag and drop the "Edit Domain" widget.

Connect "Edit Domain" to the "Data Table" widget.

Select categorical variables and apply appropriate encoding (e.g., nominal to numeric).

Step 5: Data Analysis

Drag and drop a "Data Table" widget.

Connect it to "Edit Domain" widget.

Explore descriptive statistics and demographics of your dataset.

Step 6: Data Visualization — Univariate

Drag and drop the "Distributions" widget.

Connect it to the "Edit Domain" widget.

Plot histograms for variables like Age, Income, Spending, etc.

Step 7: Data Visualization — Bivariate

Drag and drop the "Scatter Plot" widget.

Connect it to the "Edit Domain" widget.

Choose Income for X-axis and Spending for Y-axis to visualize relationships.

Final Design Overview:

File → Data Table (raw data)

File → Data Table (cleaning)

Data Table → Edit Domain (encoding)

Edit Domain → Data Table (analysis)

Edit Domain → Distributions (univariate visualization)

Edit Domain → Scatter Plot (bivariate visualization)
