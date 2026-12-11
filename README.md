# London Marathon Finishers

A Python notebook exploring London Marathon finisher data from 2014 to 2026. It combines an existing Kaggle dataset for 2014–2022 with results collected from the TCS London Marathon results website for 2023–2026.

The notebook cleans and combines the data, then creates charts comparing finish times by year, age category and gender.

<table>
  <tr>
    <td><img src="outputs/all_finishers.png" width="450" alt="Scatter plot of all London Marathon finishers"></td>
    <td><img src="outputs/finish_time_proportional_by_year.gif" width="450" alt="Proportional London Marathon finish-time animation"></td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="outputs/Time_Band.png" width="450" alt="Finish times colour-coded by finish hour"></td>
    <td><img src="outputs/finish_times_by_gender_age.png" width="450" alt="Box and Whisker by Men and Women and Age"></td>
  </tr>
</table>

## Data sources

- [London Marathon Results (2014–2022)](https://www.kaggle.com/datasets/kevinegan/london-marathon-results)
- [TCS London Marathon results](https://results.tcslondonmarathon.com/)

The notebook does not include the data files. KaggleHub downloads the Kaggle dataset when the relevant cells are run. The later results are collected by scraping the TCS results pages.

## Requirements

Python and Jupyter Notebook, plus the packages used in the notebook: `pandas`, `matplotlib`, `requests`, `beautifulsoup4` and `kagglehub`.

## Running the notebook

Open the notebook in Jupyter and run the cells in order. The Kaggle download and chart cells run as part of the analysis.

**The scraping cell makes 227 page requests and may take several hours.** Run it only if you intend to collect those results. If you already have the scraped data, load it from a local file instead.

## Fields collected from the TCS results

Overall place, gender, age category, half time, finish time and year. Runner names and runner numbers are not collected.

## Personal data

The Kaggle source dataset includes finisher full names and other personal data. The notebook removes names and other unnecessary identifying fields when preparing the data for analysis.

## Licence

The notebook’s code is available under the MIT License. The source datasets and results website data remain subject to their respective terms and conditions.
