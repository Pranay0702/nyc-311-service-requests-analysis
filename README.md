# NYC 311 Service Requests Analysis

An exploratory and statistical analysis of about 300,000 New York City 311 service requests handled by the NYPD between March and December 2015. The project looks at what people complain about, where, and how long requests take to close.

Built with Python, pandas, Matplotlib, Seaborn and SciPy as coursework for the Smart Data Discovery module (CC5067NI).

## Key findings

- **Blocked Driveway** (76,676) and **Illegal Parking** (74,021) are the most common complaints, together just over half of all requests.
- Requests take **4.31 hours** to close on average, but a small number take far longer (the longest is over 24 days).
- **The Bronx is the slowest borough** (6.09 hours) and **Manhattan the fastest** (2.94 hours). This holds for each of the five most common complaint types.
- **Brooklyn** has the most requests, with 33.3% of the total.
- Closing time differs significantly by both complaint type and borough.

## Workflow

```mermaid
flowchart TD
    A["dataset.csv<br/>300,698 rows, 53 columns"] --> B["Convert dates<br/>and calculate closing time"]
    B --> C["Drop 39 irrelevant columns"]
    C --> D["Remove rows with missing values<br/>291,107 rows remain"]
    D --> E["Summary statistics<br/>and correlation"]
    D --> F["Visual exploration"]
    D --> G["Statistical tests"]
    E --> H["Findings"]
    F --> H
    G --> H
```

## Dataset

Each row is one 311 request. After cleaning, 15 columns are kept:

| Group | Columns |
|---|---|
| Request | Unique Key, Agency, Status |
| Complaint | Complaint Type, Descriptor, Resolution Description |
| Location | Location Type, Incident Zip, City, Borough, Latitude, Longitude |
| Time | Created Date, Closed Date, Request_Closing_Time (calculated) |

The original data comes from [NYC Open Data](https://opendata.cityofnewyork.us/). This repository holds a compressed copy of the extract used here, because the full CSV (187 MB) is over GitHub's file size limit.

### Cleaning summary

```mermaid
flowchart LR
    A["300,698 rows"] -->|"9,591 rows with<br/>missing values removed"| B["291,107 rows"]
    C["53 original columns<br/>+ 1 calculated"] -->|"39 dropped"| D["15 columns"]
```

## Results

### Most common complaints

![Bar chart of the ten most common complaint types](images/top_complaint_types.png)

### Average closing time by borough

![Bar chart of average closing time in hours for each borough](images/closing_time_by_borough.png)

| Borough | Requests | Share | Average closing time (hours) |
|---|---:|---:|---:|
| Brooklyn | 96,858 | 33.3% | 4.04 |
| Queens | 79,790 | 27.4% | 4.87 |
| Manhattan | 62,033 | 21.3% | 2.94 |
| Bronx | 40,217 | 13.8% | 6.09 |
| Staten Island | 12,209 | 4.2% | 3.87 |

### Closing time by complaint type and borough

![Grouped bar chart of average closing time by complaint type and borough](images/closing_time_by_type_and_borough.png)

Derelict Vehicle complaints take the longest, averaging 9.21 hours in the Bronx.

### Monthly trend

![Line chart of the number of requests per month](images/monthly_trend.png)

Requests peak in May. March looks low because the data only starts on 29 March 2015.

## Statistical tests

Significance level: 0.05.

| Question | Test | Statistic | p-value | Result |
|---|---|---:|---:|---|
| Does closing time differ between the five most common complaint types? | One-way ANOVA | F = 1789.81 | < 0.001 | Significant difference |
| Are complaint type and borough related? | Chi-square | χ² = 73264.62 | < 0.001 | Significant association |
| Does closing time differ between boroughs? | One-way ANOVA | F = 1936.17 | < 0.001 | Significant difference |

```mermaid
flowchart TD
    Q{"What is being compared?"}
    Q -->|"Closing time across groups"| A["One-way ANOVA"]
    Q -->|"Two categories"| C["Chi-square test"]
    A --> P{"p-value below 0.05?"}
    C --> P
    P -->|"Yes, in all three tests"| R["Reject the null hypothesis"]
    P -->|"No"| N["Fail to reject"]
```

## Run it yourself

The notebook was run with Python 3.12.

1. Clone this repository and open a terminal in its folder.

2. Create an environment and install the packages:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Unpack the dataset:

   ```bash
   python -c "import gzip, shutil; shutil.copyfileobj(gzip.open('dataset.csv.gz'), open('dataset.csv', 'wb'))"
   ```

4. Open the notebook and run all cells:

   ```bash
   jupyter notebook nyc_311_analysis.ipynb
   ```

## Project structure

```text
.
├── nyc_311_analysis.ipynb   # Full analysis with outputs
├── dataset.csv.gz           # Compressed dataset
├── images/                  # Charts used in this README
├── requirements.txt         # Python packages
└── README.md
```

## Limitations

- The data covers only part of 2015 and only requests handled by the NYPD.
- Closing times are heavily skewed, so averages are affected by a few very long requests.
- With this many rows, even small differences are statistically significant. The tests show association, not cause.

## Author

Pranay Shakya
