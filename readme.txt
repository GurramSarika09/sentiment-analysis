HCI EmotiveChat: Sentiment-Aware Chatbot
- The HCI EmotiveChat project focuses on building a sentiment-aware chatbot that detects emotions from user inputs and responds empathetically. It combines Human-Computer Interaction (HCI) principles with Natural Language Processing (NLP) techniques using SVM and word embeddings. The goal is to enhance user experience by creating emotionally intelligent and contextually appropriate chatbot conversations.

Files and Directories
- goemotions_1.csv, goemotions_2.csv, goemotions_3.csv: Dataset files containing user text and their emotion labels.
- Word2vec_SVM_Chatbot.ipynb: Jupyter notebook containing the implementation of the project.

How to Run the Code:
- Ensure the dataset files (goemotions_1.csv, goemotions_2.csv, goemotions_3.csv) are placed in the same directory as the script or Jupyter notebook.
- Install the required Python packages if not already installed:
  pip install pandas numpy scikit-learn gensim nltk matplotlib
- Open and run the provided python notebook (Chatbot_SVM.ipynb) in your preferred environment (e.g., Google Colab, Jupyter Lab, Jupyter Notebook, or VS Code).

Description of the Code:
- Loads the dataset containing user text and their corresponding emotion labels.
- Cleans the text by removing HTML tags, URLs, special characters, converting to lowercase, and tokenizing the text.
- Removes stopwords and applies lemmatization to normalize the words.
- Uses pre-trained Word2Vec embeddings (Google News vectors) to convert words into dense vector representations.
- Aggregates word embeddings by averaging to form a single fixed-length sentence vector for each input.
- Encodes emotion labels using a LabelEncoder for multi-class classification.
- Splits the dataset into training and testing sets.
- Trains a Support Vector Machine (SVM) classifier with an RBF kernel on the sentence vectors.
- Evaluates the model's performance by calculating accuracy, generating a confusion matrix, and displaying a detailed classification report (precision, recall, F1-score).
- Saves the trained SVM model as a .pkl file for later use in the chatbot backend.

Output:
- Model Evaluation Metrics: Training Accuracy, Test Accuracy, Confusion Matrix, Precision, Recall, and F1-Score (Classification Report)
- Saved Model: Trained SVM model stored as svm1_rbf_model.pkl.
- Chatbot Interaction: Real-time user inputs are processed to detect emotions. The chatbot generates contextually empathetic replies based on detected emotions. Emotion is displayed alongside the chatbot's response.

Sample Response:
- User: "I'm feeling very happy today!" ➔ Detected: joy ➔ Bot: "I'm so happy for you! Tell me more!"

Authors:
- Sampath Reddy Kothakapu
- Niraali Deepak Bandi
- Nithin Thirumani
- Sarika Gurram
- Suraj Loni
