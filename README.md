# product-sales-analysis
Sales data analysis using Python, Pandas, and Matplotlib


📊 Product Sales Analysis
This project analyzes product sales data to generate insights about revenue trends and product category performance. It includes data cleaning, aggregation, and visualization using Python and Pandas.

🔧 Tools & Technologies
Python
Pandas
Matplotlib
Jupyter Notebook

📂 Project Structure
bash
Copy
Edit
├── product_analysis.ipynb       # Jupyter notebook with complete analysis
├── product_data.csv             # Sample dataset (if applicable)
├── top_categories_chart.png     # Output bar chart image
└── README.md                    # Project documentation

📈 Key Features
Converts Order_Date column into datetime format for time series operations
Calculates total daily revenue
Resamples data to fill in missing dates
Groups revenue by product category

Visualizes:
📅 Daily Revenue Trend (line chart)
🛍️ Top 5 Product Categories by Revenue (bar chart)
🖼️ Sample Output
📚 How to Use

Clone this repo:
bash
Copy
Edit
git clone https://github.com/Vijaypro12/product-sales-analysis.git

Install dependencies:
bash
Copy
Edit
pip install pandas matplotlib

Open the notebook:
bash
Copy
Edit
jupyter notebook product_analysis.ipynb

💡 Use Case
Great for practice in:
Time-series analysis
Data visualization
Sales reporting dashboards
