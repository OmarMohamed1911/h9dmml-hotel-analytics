# Hotel booking cancellations and guest review sentiment

H9DMML Data Mining & Machine Learning coursework. The two studies apply CRISP-DM to different stages of the hotel guest experience.

| Notebook | Research focus | Input file |
| --- | --- | --- |
| [Hotel booking demand](Hotel%20booking%20demand.ipynb) | Compare cancellation risk scores on later bookings, check whether historical patterns persist, and evaluate the workload of a booking review rule. | `hotel_bookings.csv` |
| [Trip Advisor Hotel Reviews](Trip%20Advisor%20Hotel%20Reviews.ipynb) | Predict three sentiment classes derived from star ratings, compare text representations and classifiers, and explain individual predictions with SHAP. | `tripadvisor_hotel_reviews.csv` |

## Setup

Use Python 3.12. Run these commands from the repository root, where both notebooks and CSV files are located.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

On macOS or Linux, replace `.\.venv\Scripts\python.exe` with `./.venv/bin/python`.

## Run the notebooks

Open each notebook with the Python kernel from the environment above and choose **Restart Kernel and Run All Cells**. Start in the repository root so relative CSV paths resolve. The notebooks run independently. Model searches may take several minutes.

To execute from PowerShell and keep the committed notebooks intact, run both commands from the repository root.

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=900 --output-dir=run-output 'Hotel booking demand.ipynb'
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=900 --output-dir=run-output 'Trip Advisor Hotel Reviews.ipynb'
```

Start with each notebook’s summary, then review the evaluation and explainability sections for results, error analysis, and limitations.

## Data sources and attribution

- `hotel_bookings.csv` contains 119,390 bookings and 32 columns. It combines the resort (H1) and city hotel (H2) data and adds a hotel-type column. Original data article by Nuno Antonio, Ana de Almeida, and Luís Nunes, *Hotel booking demand datasets*, *Data in Brief*, 22, 2019. [Original article and supplementary data](https://doi.org/10.1016/j.dib.2018.11.126) · [CSV distribution](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- `tripadvisor_hotel_reviews.csv` contains 20,491 reviews and their star ratings. The source research is Md. H. Alam, W.-J. Ryu, and S. Lee, *Joint multi-grain topic sentiment: modeling semantic aspects for online reviews*, *Information Sciences*, 339, 2016. The archived release lists CC BY-NC 4.0. The CSV is included for non-commercial coursework assessment. [Original research article](https://doi.org/10.1016/j.ins.2016.01.013) · [Archived data and licence](https://doi.org/10.5281/zenodo.1219899) · [BERD dataset record](https://berd-platform.de/records/cfnms-dv956) · [CSV distribution](https://www.kaggle.com/datasets/andrewmvd/trip-advisor-hotel-reviews) · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

SHA-256 checksums identify the input copies used in the notebooks.

| File | SHA-256 |
| --- | --- |
| `hotel_bookings.csv` | `7c2ae42a7353905ea136e5c2287f17c92c5435826598bfbb8491c6f0c7b1fc06` |
| `tripadvisor_hotel_reviews.csv` | `b1e86762f5b2e82b3d75316e6973f6deb47430873535bde76aaf3112b919524c` |