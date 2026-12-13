# Does lifting heavier lead to more muscle growth?

**Daniel T. Nguyen · CMP 262 · Project 2, Part 2**

[Open the executed notebook](Project_2.ipynb) to see the data collection, cleaning, five questions, and two annotated Seaborn charts.

Both training groups increased muscle size in all five paired measurements. The largest gap was 3.3 percentage points in elbow flexor thickness. Three measurements came from one trial, so the notebook also checks one outcome per trial. In that comparison, the largest gap was 0.4 percentage points. These selected results offer little evidence of a consistent advantage for heavier loads.

## Repository contents

| File | Purpose |
| --- | --- |
| [Project_2.ipynb](Project_2.ipynb) | Executed Python notebook with the scraper, data checks, plots, and conclusions. |
| [studies.csv](studies.csv) | Five earlier trial records coded from PubMed abstracts, including the original outcome selection and source links. |
| [pages.csv](pages.csv) | Scraped metadata for four trials and one systematic review. The unit column distinguishes participants from studies. |
| [growth.csv](growth.csv) | Five paired growth measurements extracted from three abstracts. Each value is a percent change from baseline. |
| [requirements.txt](requirements.txt) | Python packages needed to rerun the analysis. |

## Sources and methods

The HTML scraper reads five [HoldsUp](https://holdsup.app/) paper pages with Requests and BeautifulSoup. It extracts the author, year, study type, sample count, and unit. The PubMed ID links each page to its original record.

- [Mitchell (2012)](https://holdsup.app/paper/22518835)
- [Schoenfeld (2014)](https://holdsup.app/paper/24714538)
- [Schoenfeld (2015)](https://holdsup.app/paper/25853914)
- [Morton (2016)](https://holdsup.app/paper/27174923)
- [Schoenfeld (2017), review](https://holdsup.app/paper/28834797)

The notebook extracts the reported percentage changes from [Mitchell](https://pubmed.ncbi.nlm.nih.gov/22518835/), [Schoenfeld](https://pubmed.ncbi.nlm.nih.gov/25853914/), and [Fink](https://pubmed.ncbi.nlm.nih.gov/27350928/) using [NCBI EFetch](https://www.ncbi.nlm.nih.gov/books/NBK25499/). The earlier study table also includes [Lees](https://pubmed.ncbi.nlm.nih.gov/41474371/). The two trial sources overlap on three PMIDs, leaving six distinct trials after matching. The review stays separate.

## Reproduce the results

Use Python 3.12 and keep all files in the same directory. From that directory, run the following commands.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab Project_2.ipynb
```

Choose **Restart Kernel and Run All Cells**. The default setting fetches live pages. Set `LIVE = False` in the first code cell to use the December 13, 2026 snapshots. The notebook announces when it uses the saved data. The live parser targets the wording and layout of these specific records.

The growth analysis is descriptive. Missing percentages stay missing, and the program compares changes within each measurement. Different muscle measurements and repeated observations on the same people limit cross-study interpretation.
