# Dyashin-Technosoft

A collection of Jupyter Notebook exercises covering Python data analysis with Pandas and NumPy. The notebooks include basic data manipulation, descriptive statistics, and basketball and electric vehicle datasets.

## Notebooks

| Notebook | Topic |
| --- | --- |
| `2april.ipynb` | Python/Jupyter practice exercises |
| `Basic Pandas Manipulation.ipynb` | Loading, inspecting, and cleaning tabular data with Pandas |
| `Basketball1.ipynb` | Loading and exploring basketball height data |
| `Basketball2.ipynb` | Working with basketball height samples and standard error |
| `Basketball3.ipynb` | Descriptive statistics and sample measurements |
| `w3c1.ipynb` | Exploring and cleaning electric vehicle data |

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- Pandas
- NumPy
- SciPy

## Setup

Clone the repository:

```bash
git clone https://github.com/swarubm/Dyashin-Technosoft.git
cd Dyashin-Technosoft
```

Create an environment and install the required packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy scipy
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\activate
```

Start Jupyter:

```bash
jupyter notebook
```

Then open the notebook you want to run from the Jupyter interface.

## Data files

Some notebooks load CSV files that are not included in this repository yet:

- `dirty_data.csv` - used by `Basic Pandas Manipulation.ipynb`
- `basketball_heights.csv` - used by `Basketball1.ipynb`, `Basketball2.ipynb`, and `Basketball3.ipynb`
- `ElectricCarData_Clean.csv` - used by `w3c1.ipynb`

Place the required CSV files in the repository root, or update the `read_csv()` path in the notebook to match the dataset location.
