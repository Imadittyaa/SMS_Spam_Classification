# SMS_Spam_Classification
A Machine Learning project that classifies SMS messages as Spam or Ham (Not Spam) using Natural Language Processing (NLP) techniques. The model is trained on the SMS Spam Collection Dataset to identify unwanted messages and distinguish them from legitimate messages.

**data_source=** http://kaggle.com/datasets/uciml/sms-spam-collection-dataset

*I trained a two model - one is Multinomial Naive Bayes ans another is Logistics Regression*

# There is first question is "why accuracy alone is misleading when one class is much larger".
Explanation :-  **Why Accuracy Alone Is Misleading on Imbalanced Datasets**

In the **SMS Spam Collection** dataset, roughly **87% of messages are Ham (`0`)** and only **13% are Spam (`1`)**. Because one class dominates, overall accuracy hides how well the model actually detects the minority class.

#### 1. The "Dummy Classifier" Trap
If a model blindly predicts **`Ham (0)` for every single message** without learning anything:
* **Overall Accuracy:** **87%** (looks high on paper)
* **Spam Recall:** **0%** (catches zero spam messages)

#### 2. Majority Class Dominates the Formula
$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
Since True Negatives ($TN$, legitimate Ham messages) make up ~87% of all predictions, even missing half of all Spam messages (high False Negatives) barely lowers overall accuracy (e.g., dropping from 98% to 92%), despite severe real-world failure.

#### 3. Asymmetric Cost of Errors
In spam filtering, two types of mistakes carry very different consequences:
* **False Positive ($FP$):** Blocking an important legitimate SMS (high user frustration → requires high **Precision**).
* **False Negative ($FN$):** Letting spam/phishing reach the inbox (security/annoyance risk → requires high **Recall**).

#### Better Metrics to Use Instead
* **Precision:** Of all messages flagged as Spam, how many were actually Spam? $\left(\frac{TP}{TP + FP}\right)$
* **Recall:** Of all actual Spam messages, how many did the model catch? $\left(\frac{TP}{TP + FN}\right)$
* **F1-Score & PR-AUC:** Balance Precision and Recall specifically on the minority class without being inflated by True Negatives.

# This is Metrics of Multinomial Naive Bayes
                   precision    recall  f1-score   support

              0       0.98      0.99      0.99       965
              1       0.96      0.87      0.91       150
           
        accuracy                           0.98      1115
       macro avg       0.97      0.93      0.95      1115
    weighted avg       0.98      0.98      0.98      1115

# And This is Metrics of Logistics Regression
                    precision    recall  f1-score   support

              0       0.99      0.99      0.99       965
              1       0.91      0.91      0.91       150

        accuracy                           0.97      1115
       macro avg       0.95      0.95      0.95      1115
    weighted avg       0.97      0.97      0.97      1115

The Error Dataframe of nb model
 
  
    

    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }


  
    
      
      message
      Actual
      Prediction
    
  
  
    
      683
      hi sue year old work lapdancer love sex text live bedroom text sue textoperator g da ppmsg
      1
      0
    
    
      4730
      k eng rocking ash
      0
      1
    
    
      4700
      liked new mobile
      0
      1
    
    
      4071
      loan purpose even bad credit tenant welcome call noworriesloans com
      1
      0
    
    
      3979
      ringtoneking
      1
      0
    
  


    

  
    

  
    
  
    

  
    .colab-df-container {
      display:flex;
      gap: 12px;
    }

    .colab-df-convert {
      background-color: #E8F0FE;
      border: none;
      border-radius: 50%;
      cursor: pointer;
      display: none;
      fill: #1967D2;
      height: 32px;
      padding: 0 0 0 0;
      width: 32px;
    }

    .colab-df-convert:hover {
      background-color: #E2EBFA;
      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);
      fill: #174EA6;
    }

    .colab-df-buttons div {
      margin-bottom: 4px;
    }

    [theme=dark] .colab-df-convert {
      background-color: #3B4455;
      fill: #D2E3FC;
    }

    [theme=dark] .colab-df-convert:hover {
      background-color: #434B5C;
      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);
      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));
      fill: #FFFFFF;
    }
  

    
      const buttonEl =
        document.querySelector('#df-1cd43452-9a9f-4e46-9dd4-995d58547ac1 button.colab-df-convert');
      buttonEl.style.display =
        google.colab.kernel.accessAllowed ? 'block' : 'none';

      async function convertToInteractive(key) {
        const element = document.querySelector('#df-1cd43452-9a9f-4e46-9dd4-995d58547ac1');
        const dataTable =
          await google.colab.kernel.invokeFunction('convertToInteractive',
                                                    [key], {});
        if (!dataTable) return;

        const docLinkHtml = 'Like what you see? Visit the ' +
          '<a target="_blank" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'
          + ' to learn more about interactive tables.';
        element.innerHTML = '';
        dataTable['output_type'] = 'display_data';
        await google.colab.output.renderOutput(dataTable, element);
        const docLink = document.createElement('div');
        docLink.innerHTML = docLinkHtml;
        element.appendChild(docLink);
      }
