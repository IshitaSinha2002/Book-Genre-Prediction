<h1>Story Genre Classification System</h1>

<h2>Overview</h2>

<p>
This project focuses on predicting story genres from textual story excerpts using Natural Language Processing (NLP) and Machine Learning techniques.
The goal is to classify stories into genres such as:
</p>

<ul>
  <li>Fantasy</li>
  <li>Thriller</li>
  <li>Romance</li>
  <li>Sci-Fi</li>
  <li>Horror</li>
  <li>Action</li>
  <li>Mystery</li>
</ul>

<p>
The system analyzes story descriptions and learns genre-specific textual patterns to accurately predict the genre of unseen story excerpts.
</p>

<h2>Objective</h2>

<ul>
  <li>Classify story excerpts into different genres</li>
  <li>Build a complete NLP-based text classification pipeline</li>
  <li>Understand feature extraction using TF-IDF Vectorization</li>
  <li>Evaluate model performance using standard classification metrics</li>
</ul>

<h2>Dataset</h2>

<p>
The dataset used contains story summaries or excerpts along with their corresponding genre labels.
</p>
<p>Link: https://www.kaggle.com/datasets/athu1105/book-genre-prediction</p>

<p>
Each record includes:
</p>

<ul>
  <li>Story excerpt or summary</li>
  <li>Genre label</li>
</ul>

<p>
Genres include:
</p>

<ul>
  <li>Fantasy</li>
  <li>Thriller</li>
  <li>Romance</li>
  <li>Sci-Fi</li>
  <li>Horror</li>
  <li>Action</li>
  <li>Mystery</li>
</ul>

<h2>Tech Stack</h2>

<ul>
  <li>Python</li>
  <li>Pandas</li>
  <li>NumPy</li>
  <li>Scikit-learn</li>
  <li>TF-IDF Vectorization</li>
  <li>Logistic Regression</li>
  <li>Regular Expressions (Regex)</li>
  <li>Natural Language Processing (NLP)</li>
</ul>

<h2>Data Preprocessing</h2>

<p>
Text data was cleaned and prepared before model training:
</p>

<ul>
  <li>Converted text to lowercase</li>
  <li>Removed punctuation and special characters</li>
  <li>Handled missing values</li>
  <li>Created cleaned text features</li>
  <li>Prepared genre labels for classification</li>
</ul>

<p>
These preprocessing steps reduced noise and improved classification performance.
</p>

<h2>Exploratory Data Analysis (EDA)</h2>

<p>
Initial analysis was performed to understand dataset structure and genre distribution.
</p>

<ul>
  <li>Inspection of story excerpts</li>
  <li>Analysis of genre categories</li>
  <li>Understanding class distribution</li>
  <li>Identifying genre-specific keywords and themes</li>
</ul>

<p>
This helped in understanding how different genres are represented through language patterns.
</p>

<h2>Feature Engineering</h2>

<h3>TF-IDF Vectorization</h3>

<p>
TF-IDF Vectorization was used to convert textual data into numerical feature vectors.
</p>

<ul>
  <li>Transforms text into machine-readable vectors</li>
  <li>Captures important keywords and phrases</li>
  <li>Supports unigram and bigram feature extraction</li>
  <li>Reduces the influence of frequently occurring words</li>
</ul>

<p>
This enables the machine learning model to analyze textual patterns effectively.
</p>

<h2>Model Building</h2>

<h3>Algorithm Used: Logistic Regression</h3>

<ul>
  <li>Supervised learning algorithm suitable for multi-class classification</li>
  <li>Efficient for high-dimensional sparse text data</li>
  <li>Works effectively with TF-IDF features</li>
  <li>Provides fast and lightweight text classification</li>
</ul>

<p>
The model was trained on TF-IDF-transformed story excerpts to classify genres accurately.
</p>

<h2>Model Evaluation</h2>

<p>
The model was evaluated using:
</p>

<ul>
  <li><b>Accuracy Score</b> to measure overall performance</li>
  <li><b>Classification Report</b> including:
    <ul>
      <li>Precision</li>
      <li>Recall</li>
      <li>F1-score</li>
    </ul>
  </li>
</ul>

<p>
These metrics provide detailed insights into genre classification performance.
</p>

<h2>Key Insights</h2>

<ul>
  <li>Fantasy stories often contain magical or mythical elements</li>
  <li>Thriller and horror genres frequently include suspense-related vocabulary</li>
  <li>Sci-Fi stories commonly contain futuristic and technological themes</li>
  <li>Romance stories focus on emotional and relationship-oriented language</li>
  <li>TF-IDF effectively captures genre-specific textual patterns</li>
</ul>

<h2>Prediction System</h2>

<p>
A prediction system was implemented to classify genres from story excerpts.
</p>

<p>
The process involves:
</p>

<ul>
  <li>Cleaning the input text</li>
  <li>Transforming text using TF-IDF Vectorization</li>
  <li>Passing transformed vectors into the trained model</li>
  <li>Predicting the most probable story genre</li>
</ul>

<h3>Sample Input and Output</h3>

<p>
Input: A young wizard discovered an ancient dragon hidden beneath the kingdom.
</p>
<p>
Output: Fantasy
</p>
<br>
<p>
Input: A detective investigated mysterious murders inside an abandoned mansion.
</p>
<p>
Output: Thriller
</p>

<h2>Conclusion</h2>

<p>
This project demonstrates how Natural Language Processing and Machine Learning techniques can be used for story genre classification.
It showcases a complete NLP workflow including preprocessing, feature extraction, model training, evaluation, and genre prediction from textual story excerpts.
</p>
