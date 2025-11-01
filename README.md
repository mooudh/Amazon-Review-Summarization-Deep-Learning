# Amazon Review Summarization

A deep learning project that automatically generates concise summaries from Amazon product reviews using a Sequence-to-Sequence (Seq2Seq) architecture with LSTM networks.

## 📋 Overview

This project implements an encoder-decoder neural network model to automatically summarize lengthy Amazon product reviews into short, meaningful summaries. The model uses stacked LSTM layers to understand context and generate human-like summaries that capture the essence of customer reviews.

## ✨ Features

- **Automatic Text Summarization**: Generates concise summaries (max 10 words) from full reviews (max 80 words)
- **Advanced Preprocessing**: Comprehensive text cleaning including HTML tag removal, contraction expansion, stopword removal, and punctuation handling
- **Deep Learning Architecture**: 3-layer stacked LSTM encoder with attention mechanism support
- **Data Analysis**: Includes exploratory data analysis with distribution visualizations
- **Model Training**: Complete training pipeline with validation and early stopping

## 🛠️ Technologies Used

- **Python 3.x**
- **TensorFlow/Keras**: Deep learning framework
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **NLTK**: Natural language processing utilities
- **BeautifulSoup**: HTML parsing
- **Matplotlib**: Data visualization
- **Scikit-learn**: Train-test splitting

## 📊 Dataset

The project uses the Amazon Product Reviews dataset (`Reviews.csv`), which contains:
- Product reviews (Text column)
- Review summaries (Summary column)
- Various other metadata fields

**Note**: The notebook processes 100,000 rows from the dataset for training efficiency.

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/amazon-review-summarization.git
   cd amazon-review-summarization
   ```

2. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```
   
   Or install individually:
   ```bash
   pip install tensorflow pandas numpy nltk beautifulsoup4 lxml matplotlib scikit-learn jupyter
   ```

3. **Download NLTK stopwords**
   ```python
   import nltk
   nltk.download('stopwords')
   ```

4. **Download the dataset**
   - Place `Reviews.csv` in the project root directory
   - The dataset should contain columns: `Text` and `Summary`

## 📖 Usage

1. **Open the Jupyter Notebook**
   ```bash
   jupyter notebook Amazon-Review-Summarization.ipynb
   ```

2. **Run all cells** to:
   - Load and preprocess the data
   - Train the model
   - Generate summaries

## 🏗️ Model Architecture

### Encoder-Decoder Architecture

The model uses a Sequence-to-Sequence approach:

**Encoder**:
- Input embedding layer (500 dimensions)
- 3 stacked LSTM layers (500 units each)
- Returns encoder states and outputs

**Decoder**:
- Embedding layer for summary sequences
- LSTM layer initialized with encoder states
- TimeDistributed Dense layer with softmax activation

### Key Parameters
- **Latent Dimension**: 500
- **Max Text Length**: 80 words
- **Max Summary Length**: 10 words
- **Batch Size**: 512
- **Optimizer**: RMSprop
- **Loss Function**: Sparse Categorical Crossentropy

## 📈 Preprocessing Pipeline

The preprocessing includes:

1. **Text Cleaning**:
   - Convert to lowercase
   - Remove HTML tags
   - Expand contractions (e.g., "don't" → "do not")
   - Remove special characters and punctuation
   - Remove stopwords
   - Filter short words (length < 3)

2. **Summary Cleaning**:
   - Similar cleaning as text
   - Add special tokens: `sostok` (start) and `eostok` (end)

3. **Data Preparation**:
   - Remove duplicates and null values
   - Split into train/validation sets (90/10)
   - Tokenization and sequence padding

## 🎯 Results

The model was trained for multiple epochs with:
- Training loss reduction over epochs
- Validation loss monitoring for overfitting prevention
- Early stopping callback implemented

**Note**: Model performance metrics can be visualized through the training history plots generated in the notebook.

## 📝 Notebook Structure

1. **Data Loading & Exploration**
2. **Data Cleaning & Preprocessing**
3. **Length Distribution Analysis**
4. **Train-Validation Split**
5. **Tokenization**
6. **Model Building**
7. **Model Training**
8. **Results Visualization**

## 🔮 Future Improvements

- [ ] Implement attention mechanism (currently commented out)
- [ ] Fine-tune hyperparameters for better performance
- [ ] Add evaluation metrics (BLEU, ROUGE scores)
- [ ] Implement inference function for new reviews
- [ ] Add model saving/loading functionality
- [ ] Experiment with different architectures (Transformer, BERT)
- [ ] Increase dataset size for better generalization
- [ ] Add support for different summary lengths

## 📄 License

This project is open source and available for educational purposes.


## 🙏 Acknowledgments

- Amazon for providing the product reviews dataset
- TensorFlow/Keras team for the deep learning framework
- NLTK community for NLP tools and resources

---

**Note**: This project is part of a portfolio demonstrating skills in deep learning, natural language processing, and data science.

