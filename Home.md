Welcome to the Python Lab 1 wiki!

Team:2
1. Geetanjali Makineni, Class ID - 13
2. Akhil Teja Kanugolu, Class ID - 11

**Objective:**
The main objective of this assignment is to make one familiar about the basic concepts like Lists, Dictionaries, Web scraping, Multiple inheritance, Data Analysis using KNN , Multiple Linear Regression

Video Link:https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=d7b583f5-23b9-4d54-a4c0-ab7b0018499f

**Task1**:

1)Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.

```
#Calling Sublist function
def sublist(inp_list):
    list1=[]
    n=len(inp_list)
    for i in range(2**n):
        subset=[]
        for j in range(n):
            if (i&(1<<j))!=0:
                subset.append(inp_list[j])
        if subset not in list1:
            list1.append(subset)
    return list1[1:]
    
#Give Input list
input_list=[1,2,2]
print(sublist(input_list))
```
Output:
![](https://github.com/akhilkanugolu/Lab1/blob/master/q1.png)

2)Concatenate two dictionaries and sort the concatenated dictionary by value. 
```
#Concatination Using concate function
def concate(dict1, dict2): 
    result_dict = {**dict1, **dict2} 
    return result_dict 
      
# Driver code 
dict1 = {'p': 8, 'r': 5} 
dict2 = {'q': 2, 's': 9} 
dict3 = concate(dict1, dict2) 
print(dict3) 

#Sorting Based on Value
for key, value in sorted(dict3.items(), key=lambda item: item[1]):
    print("%s: %s" % (key, value))
```
Output:
![](https://github.com/akhilkanugolu/Lab1/blob/master/q2.png)

3)Python Program for Library Management System(eg: Student, Book, Faculty, Department etc.)(Use class, Inheritance, Method Overriding concepts
```

# Person Class
class Person():
#defined constructor
    def __init__(self,full_name,emailadd,p_id,phn_num):
        self.Pname = full_name
        self.email = emailadd
        self.p_id = p_id
        self.pnum = phn_num
#prints name of a person
    def getfname(self):
        print("Name : ", self.Pname)
#prints phone number
    def getphnum(self):
        print("Phone number : ", self.pnum)
#prints email address
    def getemail(self):
        print("Person email address : ", self.email)
# defined private member
    def __get_id(self):
        print("Person ID :", self.p_id)
        
class Department():
# Defined __init__ constructor   
    def __init__(self,dept,year):
        self.dept=dept
        self.Byear=year
#prints Department
    def getdept(self):
        print("Department :",self.dept)
#prints Batch Year
    def getyear(self):
        print("Batch Year :",self.Byear)

# Defined Book Details
class Book():
# Defined __init__ constructor
    def __init__(self,Book_name):
        from datetime import date,timedelta
        Booklist=["Book1","Book2","Book3"]
        BookAuthlist=["Auth1","Auth2","Auth3"]
        BookGenre=["Genre1","Genre2","Genre3"]
        self.Bname = Book_name
        if self.Bname in Booklist:
            X=input("Book is Available--Do you want to proceed Yes-Y or No-N:").upper()
            if X==('Y'):     
                self.idate = date.today()
                self.rdate = date.today()+timedelta(days=15)
                self.Bauth = BookAuthlist[Booklist.index(self.Bname)]
                self.Bgenre = BookGenre[Booklist.index(self.Bname)]
                self.getbookname()
                self.getissueddate()
                self.getreturndate()
            else:
                print("Your Booking is Cancelled")

        else:
            print("Book Not Available")
    #print book name
    def getbookname(self):
        print("Book Name :", self.Bname)
    #print author of the book
    def getbookauth(self):
        print("Author of the book :", self.Bauth)
    #print Book Genre
    def getbookgenre(self):
        print("Book Genre :", self.Bgenre)
    # print Book issued date
    def getissueddate(self):
        print("Book issued on :",self.idate)
    # print Book returned date
    def getreturndate(self):
        print("Book should be returned on :",self.rdate)
        
# Multiple inheritance, Faculty Class inherits Person,Department,Book

class Faculty(Person,Department,Book):
    def __init__(self,full_name,emailadd,p_id,phn_num,dept,year,Book_name):
        self.getprofession()
        super().__init__(full_name,emailadd,p_id,phn_num)
        Department.__init__(self,dept,year)
        Book.__init__(self,Book_name)
    
    def getprofession(self):
        print("Welcome UMKC Faculty")

# Multiple inheritance, Student Class inherits Person,Department,Book
class Student(Person,Department,Book):
    def __init__(self,full_name,emailadd,p_id,phn_num,dept,year,Book_name):
        self.getprofession()
        super().__init__(full_name,emailadd,p_id,phn_num)
        Department.__init__(self,dept,year)
        Book.__init__(self,Book_name)

    #Method OverRidding
    def getprofession(self):
        print("Welcome UMKC Student")

stud1 = Student("Akhil Teja Kanugolu","akhil@gmail.com","16297766","9842456635","ECE","2014-18","Book2")
stud1.getprofession()
print("################# Student Details  ###########################")
stud1.getfname()
stud1.getemail()
stud1.getphnum()
print("################# Department Details  #######################")
stud1.getdept()
stud1.getyear()      
print("################# Book Details  #############################")
stud1.getbookname()
stud1.getbookauth()
stud1.getbookgenre()
print("################ Book Issuing Details : #####################")
stud1.getissueddate()
stud1.getreturndate()


fac1 = Faculty("Geetanjali Makineni","geeta@gmail.com","16290659","8164420251","CSE","2001-18","Book1")
fac1.getprofession()
print("################# Faculty Details  ###########################")
fac1.getfname()
fac1.getemail()
fac1.getphnum()
print("################# Department Details  #######################")
stud1.getdept()
stud1.getyear()      
print("################# Book Details  #############################")
fac1.getbookname()
fac1.getbookauth()
fac1.getbookgenre()
print("################ Book Issuing Details : #####################")
fac1.getissueddate()
fac1.getreturndate()

```
Output:
![](https://github.com/akhilkanugolu/Lab1/blob/master/q3.1.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q3.2.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q3.3.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q3.4.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q3.5.png)

4)Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/and fetch the course name and overview of course.Hint:Use BeautifulSoup package.

```
from bs4 import BeautifulSoup
import urllib.request


url = "https://catalog.umkc.edu/course-offerings/graduate/comp-sci/"
source_code = urllib.request.urlopen(url)
soup = BeautifulSoup(source_code, "html.parser")

    
for block in soup.find_all('div',{"class":"courseblock"}):
    title = block.find('span',{'class':'title'})
    over_view = block.find('p',{'class':'courseblockdesc'})
    result = "Course Title:"+str(title.text) + "\n" +"Course Overview:"+ str(over_view.text.strip())
    print(result+"\n")
    
```
Output:
![](https://github.com/akhilkanugolu/Lab1/blob/master/q4.png) 

5)Pick  any  dataset  from  the  dataset  sheet  in  the  class  sheet  or  online  which includes both numeric and non-numeric features a.  Perform  exploratory  data  analysis  on  the  data  set  andplot  different patterns(like Handling null values, removing the features notcorrelated to the target class, encoding the categorical features, ...) b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.
```
# Importing the libraries
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

# visualization
import seaborn as sns

# Importing the dataset
social_data = pd.read_csv('Social_Network_Ads.csv')

#describing data
social_data.describe()

#Dropping User ID
social_data = social_data.drop(['User ID'], axis=1)

# Splitting the dataset into the Training set and Test set
from sklearn.model_selection import train_test_split
social_data_train, social_data_test = train_test_split(social_data, test_size = 0.25, random_state = 0)
combine = [social_data_train, social_data_test]

####Correlating numerical features
g = sns.FacetGrid(social_data_train, col='Purchased')
g.map(plt.hist, 'Age', bins=20)

g = sns.FacetGrid(social_data_train, col='Purchased')
g.map(plt.hist, 'EstimatedSalary', bins=20)

# Encoding categorical data
for dataset in combine:
    dataset['Gender'] = dataset['Gender'].map( {'Female': 1, 'Male': 0} ).astype(int)

X_train=social_data_train.drop('Purchased',axis=1)
Y_train=social_data_train['Purchased']
X_test=social_data_test.drop('Purchased',axis=1)
Y_test=social_data_test['Purchased']

# Feature Scaling
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)

#Fitting Naive Bayes
from sklearn.naive_bayes import GaussianNB
nb=GaussianNB()
nb.fit(X_train, Y_train)
nb_pred= nb.predict(X_test)
acc_nb= round(nb.score(X_train, Y_train) * 100, 2)
print("Naive Bayes accuracy is:", acc_nb)

# Fitting SVM to the Training set
from sklearn.svm import SVC
svc = SVC()
svc.fit(X_train, Y_train)
svc_pred= svc.predict(X_test)
acc_svc= round(svc.score(X_train, Y_train) * 100, 2)
print("svm accuracy is:", acc_svc)

# Fitting KNN to the Training set
from sklearn.neighbors import KNeighborsClassifier
knn= KNeighborsClassifier(n_neighbors= 3)
knn.fit(X_train, Y_train)
knn_pred= knn.predict(X_test)
acc_knn= round(knn.score(X_train, Y_train) * 100, 2)
print("KNN accuracy is:",acc_knn)

# Making the Confusion Matrix
from sklearn.metrics import confusion_matrix
cmNb = confusion_matrix(Y_test, nb_pred)
cmSVC = confusion_matrix(Y_test, svc_pred)
cmKnn = confusion_matrix(Y_test, knn_pred)

print("Naive Bayes\n",cmNb)
print("SVC\n",cmSVC)
print("Knn\n",cmKnn)
```
Output:

![](https://github.com/akhilkanugolu/Lab1/blob/master/q5.1.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q5.2.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q5.3.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q5.4.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q5.5.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q5.6.png)


6)Choose  any  dataset  of  your  choice.  Apply  K-means  on  the  dataset  and visualize the clusters using matplotlib or seaborn.a. Report which K is the best using the elbow method.b.  Evaluate  with  silhouette  score  or  other  scores  relevant  for  unsupervised approaches (before applying clustering cleanthe data set with the EDA learned in the class)
```
# K-Means Clustering

# Importing the libraries
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

import pandas as pd

# Importing the dataset
dataset = pd.read_csv('Mall_Customers.csv')
dataset.isna().sum()
dataset.fillna(dataset.mean(),inplace=True)
dataset.isna().sum()

X = dataset.iloc[:, [3, 4]].values
y = dataset.iloc[:, 3].values

# Using the elbow method to find the optimal number of clusters
from sklearn.cluster import KMeans
wcss = []
for i in range(1, 11):
    kmeans = KMeans(n_clusters = i, init = 'k-means++', random_state = 42)
    kmeans.fit(X)
    wcss.append(kmeans.inertia_)
plt.plot(range(1, 11), wcss)
plt.title('The Elbow Method')
plt.xlabel('Number of clusters')
plt.ylabel('WCSS')
plt.show()


from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
# Fit on training set only.
scaler.fit(X)
# Apply transform to both the training set and the test set.
X= scaler.transform(X)


# Fitting K-Means to the dataset
kmeans = KMeans(n_clusters = 5, init = 'k-means++', random_state = 42)
y_kmeans = kmeans.fit_predict(X)

# predict the cluster for each data point
from sklearn import metrics
score = metrics.silhouette_score(X, y_kmeans)
print('Silhouette score for 5 clusters after scaled',score)

# Visualising the clusters
plt.scatter(X[y_kmeans == 0, 0], X[y_kmeans == 0, 1], s = 100, c = 'red', label = 'Cluster 1')
plt.scatter(X[y_kmeans == 1, 0], X[y_kmeans == 1, 1], s = 100, c = 'blue', label = 'Cluster 2')
plt.scatter(X[y_kmeans == 2, 0], X[y_kmeans == 2, 1], s = 100, c = 'green', label = 'Cluster 3')
plt.scatter(X[y_kmeans == 3, 0], X[y_kmeans == 3, 1], s = 100, c = 'cyan', label = 'Cluster 4')
plt.scatter(X[y_kmeans == 4, 0], X[y_kmeans == 4, 1], s = 100, c = 'magenta', label = 'Cluster 5')
plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1], s = 300, c = 'yellow', label = 'Centroids')
plt.title('Clusters of customers')
plt.xlabel('Annual Income (k$)')
plt.ylabel('Spending Score (1-100)')
plt.legend()
plt.show()
```

Output:

![](https://github.com/akhilkanugolu/Lab1/blob/master/q6.1.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q6.2.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q6.3.png)

7)Write a program in which take an Input file, use the simple approach below to summarize a text file:Link to input file: https://umkc.box.com/s/7by0f4540cdbdp3pm60h5fxxffefsvrwa. Read the data from a file.b. Tokenize the text into words and apply lemmatization technique on each word.c. Find all the trigrams for the words.d. Extract the top 10 of the most repeated trigrams based on their count.e. Go through the text in the file.f. Find all the sentences with the most repeated tri-grams.g. Extract those sentences and concatenate.h. Print the concatenated result
```
from bs4 import BeautifulSoup
import urllib.request
import requests
import pandas as pd

search = input('type "s" to start wikiScrap, type "q" to exit:')
if search == 'q' or search == 'Q':
    print("Quiting...")
    exit()
else:
    print("Creating .txt file ...")
    file = open('input.txt', 'a+', encoding='utf-8')
    url ="https://public.boxcloud.com/api/2.0/internal_files/413465789782/versions/437018393782/representations/text/content/?access_token=1!URUi9eABUoDw-7g-z-utebtVH3-OmA_Xrp2HgFdGss0Gmq-j3jO7AxiT1A7D2xwiNAXW12OYJnzrWcRMA3PWW3Iz3d9ij6sdM0CgkuQ08hbIakZ2Iev0aa1eCxibi46I1g4oP3Egvg6X7riDne8MXYdyhNhWOdoe1lxlOAIVnKXjqwY3bF8UGpGfWBlXDSO6Ptc3AWpltx42m1yISPezsjpUKGflHtSsBYnEaBokMvY_-LOWKiIXLg2176k0AW3KwXe6UQhEioD3wS74e84L4BQxKIVUM6rPx1R9a82wfbqBx1vbBVZ_a5g1dgdX9rMEfQgt_XvLecXxXL7Xw9SmM96mghcLkcj5V3kB5tpwyE5tmcjaJA0aZr6TY6SWqfhhxdw1lalOOIVivo6-6HQgtuZg3vnMD93ca5v5pgsuFf80ePL8mJepggIdc61mU1WtEUordE-RXoXd7sgcfPKV0VuNLDo7aprmJAyPf9YmGHDCBo6SCSrS5Pk7FnWBEA0pQJ3x_jYAAn9A_ekp2ecRQ8fZZtXMkDZmT-uHwN46LuCTAF7zPxSgWARz2iTsILQ.&shared_link=https%3A%2F%2Fumkc.app.box.com%2Fs%2F7by0f4540cdbdp3pm60h5fxxffefsvrw&box_client_name=box-content-preview&box_client_version=2.36.0"
    headers= {'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.95 Safari/537.36'}
    r = requests.get(url,headers=headers)
    soup = BeautifulSoup(r.content, 'html.parser') 
    file.write(str(soup))
    print(soup)

import nltk
nltk.download('punkt')
nltk.download('averaged_perceptron_tagger')
nltk.download('maxent_ne_chunker')
nltk.download('words')
nltk.download('wordnet')

#Opening the saved input Files
sentence = open('input.txt', encoding="utf8").read()

# Tokenization
stokens = nltk.sent_tokenize(sentence)
wtokens = nltk.word_tokenize(sentence)

print("\nWord  Tokenization:\n")
print(wtokens)
print("\nSentence  Tokenization:\n")
print(stokens)
    
# Lemmatization
from nltk.stem import WordNetLemmatizer
lemmatizer = WordNetLemmatizer()
print("\nPOS / Lemmatization\n")

for t in wtokens:
        print("Lemmatizer:", lemmatizer.lemmatize(t), ",    With POS=a:", lemmatizer.lemmatize(t, pos="a"))

# Trigram
from nltk.util import ngrams
print("\nTrigram\n")
trigrams=ngrams(wtokens,3)
trigram_list=[]
for trigram in trigrams:
    trigram_list.append(trigram)
    print(trigram)
    
#Caluclating Frequency   
wordFreq=nltk.FreqDist(trigram_list)
top_ten=wordFreq.most_common(10)
print("Top 10 Repeated Trigrams\n",top_ten) 


#Check sentences
concate=""

for j in range(len(top_ten)):
    for sen in stokens:
        token = nltk.word_tokenize(sen)
        trigrams = list(ngrams(token, 3))
        if top_ten[j][0] in trigrams:
            print("-->",sen)
            concate=concate+" "+sen

   
print("\n#################### Concatation of Sentences ######################\n",concate)

```

Output:

![](https://github.com/akhilkanugolu/Lab1/blob/master/q7.1.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q7.2.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q7.3.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q7.4.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q7.5.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q7.6.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q7.7.png)

8)Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model  using  RMSE  and  R2  and  also  report  if  you  saw  any  improvement before and after the EDA.
```
# Multiple Linear Regression

# Importing the libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt


# Importing the dataset
dataset = pd.read_csv('50_Startups.csv')

#Checking Nulls
nulls = pd.DataFrame(dataset.isnull().sum().sort_values(ascending=False)[:5])
nulls.columns  = ['Null Count']
nulls.index.name  = 'Feature'
print(nulls)

#Correlation
numeric_features  = dataset.select_dtypes(include=[np.number])
corr = numeric_features.corr()
print("Correlation\n",corr['Profit'].sort_values(ascending=False)[1:4],'\n')

#Splitting Independant and Dependant 
X = dataset.iloc[:, :-1].values
y = dataset.iloc[:, 4].values

#Checking Skew
print("Skew\n",dataset.Profit.skew())
plt.hist(dataset.Profit)
plt.show()

# Encoding categorical data
from sklearn.preprocessing import LabelEncoder, OneHotEncoder
labelencoder = LabelEncoder()
X[:, 3] = labelencoder.fit_transform(X[:, 3])
onehotencoder = OneHotEncoder(categorical_features = [3])
X = onehotencoder.fit_transform(X).toarray()

# Avoiding the Dummy Variable Trap
X = X[:, 1:]

# Splitting the dataset into the Training set and Test set
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)

# Fitting Multiple Linear Regression to the Training set
from sklearn.linear_model import LinearRegression
regressor = LinearRegression()
regressor.fit(X_train, y_train)

# Predicting the Test set results
y_pred = regressor.predict(X_test)

##Evaluate the performance 
print ("R^2 is: \n", regressor.score(X_test, y_test))

from sklearn.metrics import mean_squared_error
print ('RMSE is: \n', mean_squared_error(y_test, y_pred))
```

Output:

![](https://github.com/akhilkanugolu/Lab1/blob/master/q8.1.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q8.2.png)
![](https://github.com/akhilkanugolu/Lab1/blob/master/q8.3.png)