# Web Scraping & Sentiment Analysis Projects

## Overview
Advanced NLP projects combining web scraping, Indonesian text processing, and deep learning for sentiment analysis. Features real-world applications including cafe review analysis and social media sentiment.

## Projects

### Cafe Review Analysis (Thesis Project)

Complete end-to-end NLP pipeline from data collection to sentiment analysis.

#### 1. Cafe Review Analysis with LSTM
**File**: `Cafe-Review-LSTM.ipynb`

Comprehensive sentiment analysis of cafe reviews from Bandung, Indonesia.

**Technologies**:
- Web Scraping (BeautifulSoup, Selenium)
- LSTM (Long Short-Term Memory) networks
- Indonesian NLP processing
- Deep Learning (TensorFlow/Keras)

**Features**:
- Scraped reviews from PergiKuliner Bandung
- Indonesian text preprocessing
- Custom LSTM architecture for sentiment classification
- Multi-class sentiment analysis

**Dataset**: Cafe reviews from 480+ cafes in Bandung

---

#### 2. Cafe Review Analysis with IndoBERT
**File**: `Cafe-Review-IndoBERT.ipynb`

Enhanced version using state-of-the-art transformer model for Indonesian language.

**Technologies**:
- IndoBERT (Indonesian BERT)
- Transformer-based NLP
- HuggingFace Transformers
- Transfer Learning

**Features**:
- Pre-trained IndoBERT model fine-tuning
- Improved sentiment accuracy
- Contextual understanding of Indonesian reviews
- Advanced text classification

**Highlights**: Leveraging transformer architecture for Indonesian sentiment

---

#### 3. Cafe Data Scraper (Version 1)
**File**: `Cafe-Scraper-v1.ipynb`

Web scraping implementation for collecting cafe review data.

**Technologies**:
- BeautifulSoup
- Requests library
- Selenium (if needed)

**Features**:
- Automated data collection from PergiKuliner
- 480+ cafes scraped
- Review text extraction
- Rating and metadata collection

**Target**: Bandung cafe reviews

---

#### 4. Cafe Data Scraper (Version 2)
**File**: `Cafe-Scraper-v2.ipynb`

Improved scraping implementation with better structure.

**Technologies**:
- Enhanced web scraping
- Error handling
- Data validation

**Features**:
- More robust scraping logic
- Better data quality
- Structured data output
- Duplicate handling

---

#### 5. IndoBERT Sentiment Labeling
**File**: `IndoBERT-Labeling.ipynb`

Automated sentiment labeling using IndoBERT pre-trained model.

**Technologies**:
- IndoBERT-base-p2 model
- HuggingFace Transformers
- Python NLP libraries

**Features**:
- Automated sentiment labeling
- Transfer learning application
- High-quality labels for training data
- Indonesian language understanding

**Use Case**: Creating labeled dataset for supervised learning

---

### Social Media Sentiment Analysis

#### 6. Tweet Sentiment Analysis (Skripsi/Thesis)
**File**: `Tweet-Sentiment-NaiveBayes.ipynb`

Sentiment analysis of tweets about online learning during pandemic.

**Technologies**:
- Naive Bayes classifier
- Indonesian text preprocessing
- Twitter data analysis
- Scikit-learn

**Features**:
- Text normalization for Indonesian tweets
- Stopword removal
- Stemming/lemmatization
- TF-IDF vectorization
- Binary/multi-class sentiment classification

**Dataset**: Indonesian tweets about online learning (Pembelajaran Daring)

**Application**: Understanding public sentiment during pandemic education shift

---

## Key Technologies

### Web Scraping
- BeautifulSoup
- Selenium
- Requests
- Data extraction and parsing

### NLP Processing
- Indonesian text preprocessing
- Tokenization
- Stopword removal (Indonesian)
- Stemming (Sastrawi)
- Text normalization

### Deep Learning
- LSTM networks
- IndoBERT (Transformer)
- Transfer learning
- Fine-tuning pre-trained models

### Traditional ML
- Naive Bayes
- TF-IDF vectorization
- Feature engineering

## Indonesian NLP Challenges

### Language-Specific Issues
- Informal language and slang
- Code-mixing (Indonesian-English)
- Abbreviations and emoticons
- Regional dialects

### Solutions Implemented
- Custom preprocessing pipelines
- Indonesian-specific libraries (Sastrawi)
- Pre-trained IndoBERT models
- Context-aware sentiment analysis

## Applications

### Business Intelligence
- Customer feedback analysis
- Service quality assessment
- Brand sentiment monitoring
- Competitive analysis

### Academic Research
- Thesis projects
- NLP research
- Indonesian language processing
- Sentiment analysis methodologies

### Social Media Analytics
- Public opinion analysis
- Trend detection
- Crisis monitoring
- Engagement insights

## Skills Demonstrated

### Technical Skills
- End-to-end NLP pipeline development
- Web scraping and data collection
- Indonesian language processing
- Deep learning model training
- Transformer model fine-tuning
- Data preprocessing and cleaning

### Domain Expertise
- Indonesian NLP
- Sentiment analysis
- Social media analytics
- Customer review analysis

### Tools & Frameworks
- TensorFlow/Keras
- HuggingFace Transformers
- BeautifulSoup
- Pandas
- Scikit-learn
- Sastrawi (Indonesian stemmer)

## Results

- **High Accuracy**: Improved sentiment classification with IndoBERT
- **Large-Scale Data**: 480+ cafes with thousands of reviews
- **Real-World Impact**: Actionable insights for cafe businesses
- **Academic Contribution**: Thesis-level research in Indonesian NLP

## Future Enhancements

- Real-time sentiment monitoring
- Aspect-based sentiment analysis
- Multi-domain sentiment models
- Sentiment trend visualization
- Integration with business dashboards

## Note

These projects represent comprehensive work in Indonesian NLP, combining modern web scraping techniques with state-of-the-art deep learning models for practical sentiment analysis applications.
