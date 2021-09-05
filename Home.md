# ICE 1 
## By: Aashish Pandey, aashishpandey@my.unt.edu
##     Anjan Shrestha. anjanshrestha@my.unt.edu 


The project consists of the following steps:

1. [Raw Dataset](https://github.com/helloaashish/Feature-Engineering/tree/master/ICE1/00.%20Raw%20dataset/autonomous) <br>
    The first step in this assignment was to create a raw dataset by news scraping. We performed web scraping in four different news articles related to autonomous vehicles. The news articles were primarily focused on challenges and opportunities in autonomous vehicles. Hence, we decided to choose those two category for the classification problem. In this step, we extracted the news, mapped the body part with the titles and removed the extra tags. Finally, we saved that data into 14 different txt file(6 for opportunities and 8 for challenges).
2. [Dataset Creation](https://github.com/helloaashish/Feature-Engineering/tree/master/ICE1/01.%20Dataset%20Creation)<br>
 The second step was to create a csv file (**News_dataset.csv**) with columns 'File_Name','Content', 'Category' and 'Complete-Filename'. All these features are extracted from previously created Raw Dataset.
<img width="1051" alt="Screen Shot 2021-09-05 at 6 09 34 PM" src="https://user-images.githubusercontent.com/43627772/132144031-75e88b94-75f9-4d03-8b5f-1b47e7829284.png"> <br>
3. [Exploratory Data Analysis](https://github.com/helloaashish/Feature-Engineering/tree/master/ICE1/02.%20Exploratory%20Data%20Analysis) <br>
This step involves in performing the data analysis. We looked at the class distribution and news length distribution of our dataset and the distribution looked balanced. The results are shown in the charts below.
<img width="916" alt="Screen Shot 2021-09-05 at 6 30 27 PM" src="https://user-images.githubusercontent.com/43627772/132144356-f3a914c6-41af-46a2-9b9d-c06cabfc7e8f.png">
<img width="937" alt="Screen Shot 2021-09-05 at 6 30 56 PM" src="https://user-images.githubusercontent.com/43627772/132144357-302c39aa-ad71-4b2e-8611-aff36931d33d.png">
<img width="895" alt="Screen Shot 2021-09-05 at 6 31 05 PM" src="https://user-images.githubusercontent.com/43627772/132144359-aad405ef-6757-4dbe-875f-ca5cf639f642.png">
<img width="898" alt="Screen Shot 2021-09-05 at 6 31 18 PM" src="https://user-images.githubusercontent.com/43627772/132144369-5beba37f-a069-49aa-9d43-f9fe6e2f74b3.png">
<img width="841" alt="Screen Shot 2021-09-05 at 6 31 28 PM" src="https://user-images.githubusercontent.com/43627772/132144377-88e9402b-97e2-43fa-a2c2-40a7c998d221.png"> 

4. [Feature Engineering](https://github.com/helloaashish/Feature-Engineering/tree/master/ICE1/03.%20Feature%20Engineering)<br>
This task was performed in three different steps: Text Cleaning, Label Encoding, and Text Representation. First, we cleaned our text data by removing special characters, stop words, punctuation, possessive nouns, stemming and case transformation techniques. Then we encoded the category labels into '0' and '1' (as our classification problem was binary classification). And finally, text representation was done using TF-IDF vectors. Also, we performed train-test split with 85% for training and 15% for testing.
5. [Model Training](https://github.com/helloaashish/Feature-Engineering/tree/master/ICE1/04.%20Model%20Training)<br>
Finally, we trained two different Machine Learning models (SVM and KNN) using our dataset. Although our Dataset was not big enough to create robust models. However, we were able to generate results using the created dataset. The results for both ML models are shown below.

<img width="878" alt="Screen Shot 2021-09-05 at 6 51 18 PM" src="https://user-images.githubusercontent.com/43627772/132144793-2dad84cd-bf1a-45a1-abf3-94a2dfd577a7.png"> SVM Confusion Matrix
<img width="831" alt="Screen Shot 2021-09-05 at 6 51 58 PM" src="https://user-images.githubusercontent.com/43627772/132144799-d4cb16da-e710-42f9-8b98-7b4a983be38d.png"> KNN Confusion Matrix




