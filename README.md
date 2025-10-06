# N-Gram Language Model Project

Welcome to the N-Gram Language Model Project! This repository contains a Python-based implementation of a trigram language model trained on a dataset of tweets (`twits.txt`). The model generates sentences, calculates their perplexity, and saves the results for analysis.

## Overview

This project demonstrates:
- Text preprocessing (lowercasing, tokenization, OOV handling).
- Building a trigram model for natural language generation.
- Sentence generation using the n-gram model.
- Perplexity calculation to evaluate model performance.
- Visualization of perplexity distribution and data export to CSV.

The code is implemented in Jupyter Notebook (`auto_complete.ipynb`) and includes detailed comments for clarity.

---

## Notes for Downloading 📥

- **Download the Notebook**: Ensure you download `auto_complete.ipynb` from the repository to run the code locally.
  - **Note**: Right-click the file in the repository and select "Download" or use the "Raw" button to copy the content and save it as `.ipynb`.
- **Download the Data**: The dataset `twits.txt` is located in the `../Data/` directory. Download it separately and place it in the correct path relative to the notebook.
  - **Note**: If the `Data` folder is missing, create it manually and add `twits.txt` after downloading.
- **Dependencies**: Install required libraries (e.g., `nltk`, `pandas`, `matplotlib`) using `pip install -r requirements.txt` (create a `requirements.txt` with `nltk`, `pandas`, `matplotlib` if needed).
  - **Note**: Run `nltk.download('punkt')` in the notebook or terminal to download the NLTK tokenizer data.

---

## Guide to Use 🚀

### Prerequisites
- Python 3.x installed.
- Jupyter Notebook or a compatible IDE (e.g., VS Code with Jupyter extension).
- Required libraries installed (see Notes above).

### Steps to Run the Project

1. **Clone or Download the Repository**
   - Clone using `git clone <repository-url>` or download the ZIP and extract it.
   - **Sharp Note 🚨**: Ensure the `Data` folder and `twits.txt` are in the correct path (`../Data/twits.txt`) relative to the notebook.

2. **Install Dependencies**
   - Run `pip install nltk pandas matplotlib` in your terminal or create a `requirements.txt` and use `pip install -r requirements.txt`.
   - **Sharp Note 🚨**: Verify NLTK's `punkt` tokenizer is downloaded to avoid tokenization errors.

3. **Open the Notebook**
   - Launch Jupyter Notebook with `jupyter notebook` and open `auto_complete.ipynb`.
   - **Sharp Note 🚨**: Ensure the kernel is set to Python 3 and the working directory matches the project root.

4. **Run the Cells**
   - Execute each cell sequentially to preprocess data, build the model, generate sentences, and save results.
   - **Sharp Note 🚨**: Check for errors in file paths or missing dependencies if cells fail.

5. **Analyze Results**
   - View generated sentences and their perplexity in the notebook output.
   - Open `generated_sentences.csv` to see 500 sentences with their perplexity scores.
   - **Sharp Note 🚨**: Use a spreadsheet tool (e.g., Excel) or `pandas` to analyze the CSV data further.

---

## Project Structure

- `auto_complete.ipynb`: Main Jupyter Notebook with the full implementation.
- `generated_sentences.csv`: Output file containing 500 generated sentences and their perplexity scores.
- `../Data/twits.txt`: Input dataset (ensure correct path).
- `README.md`: This file with project documentation.

---

## Features

- **Text Preprocessing**: Converts text to lowercase, removes special characters, and adds `<s>` and `</s>` tokens.
- **N-Gram Model**: Builds a trigram model to predict the next word based on the previous two words.
- **Sentence Generation**: Creates coherent sentences up to a maximum length (default 15 tokens).
- **Perplexity Calculation**: Evaluates model performance with a smoothed log-probability approach.
- **Visualization**: Plots a histogram of perplexity scores for generated sentences.

---

## Contributing

Feel free to fork this repository, improve the code, or suggest enhancements! Submit pull requests or open issues for bugs or feature requests.

---

## License

This project is open-source under the MIT License. See the `LICENSE` file for details (create one if needed).

---

## Contact

For questions or support, reach out via the repository's issue tracker or contact the maintainer.

Happy coding! 😄

