# Chaotic Neural Architecture Search with Cosine Similarity for Accurate Fake News Detection

This code was written in the article "Chaotic Neural Architecture Search with Cosine Similarity for Accurate Fake News Detection." Please cite it in your academic work.

## Project Structure

- `ccsdpso_covid.ipynb`: Jupyter Notebook for the Covid dataset.
- `ccsdpso_syrian.ipynb`: Jupyter Notebook for the Syrian dataset.
- `input/`: Contains the datasets. The pre-trained model must be downloaded separately.
  - `TemizCovid_Etiketli.csv`: The Covid dataset.
  - `TemizlenmisSyrian_Etiketli.csv`: The Syrian dataset.
- `output/`: This directory will be created to store output files.
- `requirements.txt`: Required Python packages.

## How to Run

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/EmrullahGUNDUZALP/CCS-DPSO-Fake-News-Detection.git
    cd CCS-DPSO-Fake-News-Detection
    ```

2.  **Set up Environment & Install Dependencies:**
    ```bash
    conda create -n ccsdpso_env python=3.10
    conda activate ccsdpso_env
    pip install -r requirements.txt
    ```

3.  **Download Pre-trained Model (IMPORTANT):**
    This project requires the `crawl-300d-2M.vec` pre-trained word vectors from fastText.
    - Download it from: [https://fasttext.cc/docs/en/english-vectors.html](https://fasttext.cc/docs/en/english-vectors.html)
    - Unzip the file and place `crawl-300d-2M.vec` inside the `input/` directory.

4.  **Run the Experiment:**
    Open either `ccsdpso_covid.ipynb` or `ccsdpso_syrian.ipynb` in a Jupyter environment and run all cells.

## Citation