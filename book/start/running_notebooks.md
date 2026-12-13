# Running the notebooks

All notebooks run in [Google Colab](https://colab.research.google.com), a free hosted Jupyter environment that requires only a Google account. No installation is needed.

## Opening a notebook

Every notebook page in this book has a rocket icon at the top; choose **Colab** to open the notebook. Each Canvas module also has a page with an **Open in Colab** button for its notebook. The notebook opens in read-only mode from the course repository.

## Saving your own copy

To keep your changes, choose **File → Save a copy in Drive** in Colab. Your copy is stored in the folder *Colab Notebooks* of your Google Drive. Submit your copy (downloaded as `.ipynb`) in Canvas when an assignment asks for it.

## Data and problems

Each notebook loads everything it needs. Benchmark functions and toy problems are generated in code, standard datasets come from scikit-learn, and small files are downloaded from the [`data/`](https://github.com/lndecastro/NaturalComputing_2027/tree/main/book/data) folder of the course repository in the first cell. You never need to upload a file to run the notebooks.

## Running locally (optional)

Students who prefer a local environment can clone the repository and run the notebooks in Jupyter:

```bash
git clone https://github.com/lndecastro/NaturalComputing_2027.git
cd NaturalComputing_2027
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install numpy scipy matplotlib scikit-learn qiskit jupyter
jupyter notebook book/notebooks
```
