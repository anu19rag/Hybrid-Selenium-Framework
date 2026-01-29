📌 Hybrid Selenium Automation Framework

A Hybrid Selenium Test Automation Framework built using Python + Selenium + Pytest that combines Keyword-Driven and Page Object Model (POM) design for scalable, reusable, and maintainable test automation.
This framework supports data-driven testing, modular page objects, and HTML reporting, making it suitable for real-world regression testing projects.

🚀 Features
✅ Keyword Driven Testing (CSV based steps)
✅ Page Object Model (POM) design
✅ Data Driven approach
✅ Reusable utilities
✅ Pytest execution
✅ HTML Reports
✅ Easy to scale & maintain

🛠 Tech Stack
Python
Selenium WebDriver
Pytest
Pandas
Pytest-HTML
YAML Config

📁 Project Structure
HybridSeleniumFramework/
│── config/
│── pages/
│── keywords/
│── tests/
│── testdata/
│── utils/
│── reports/
│── requirements.txt

⚙️ Installation
pip install -r requirements.txt

▶️ Run Tests
Run normally:
pytest -v

Run with HTML report:
pytest --html=reports/report.html


Open:
reports/report.html

🧩 Framework Flow
Test steps defined in CSV
Keywords mapped to actions
POM handles page elements
Pytest executes tests
HTML report generated

💡 Use Cases
Regression Testing
Functional Testing
Data Driven Testing

Scalable Automation Proje
