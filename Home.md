ICE-1 

# Feature Engineering ICE 1

## Team Members

   - Soumya Bhandari
   - Divya Geethanjali
   - Amaanullah Shareef
   - Syed Araib Karim


## Code

### Creating Dataset

`import urllib.request,sys,time`

`from bs4 import BeautifulSoup`

`import requests`

`import pandas as pd`

`import bs4`

`import requests`

`def scrapWebPage(url):`
  `response = requests.get(url)`
  `if response is not None:`
    `html = bs4.BeautifulSoup(response.text, 'html.parser')`
   ` #title = html.select("#firstHeading")[0].text`
    `paragraphs = html.select("p")`
    `articleText = ""`
    `for para in paragraphs:`
        `articleText +=  para.text.strip('\n')`
        `#print (para.text)`
    `# just grab the text up to contents as stated in question`
    `#intro = '\n'.join([ para.text for para in paragraphs[0:5]])`
    `#print (intro)`
    `return articleText`

`alllinks = []`
`alllinks.append(scrapWebPage("https://en.wikipedia.org/wiki/Self-driving_car"))`
`alllinks.append(scrapWebPage("https://www.pnas.org/content/116/16/7684"))`
`alllinks.append(scrapWebPage("https://searchenterpriseai.techtarget.com/definition/driverless-car"))`

`alllinks.append(scrapWebPage("https://searchenterpriseai.techtarget.com/definition/driverless-car"))`
`alllinks.append(scrapWebPage("https://www.synopsys.com/automotive/what-is-autonomous-car.html"))`
`alllinks.append(scrapWebPage("https://www.which.co.uk/reviews/new-and-used-cars/article/driverless-cars-what-are-autonomous-vehicles-atNd01y1VaMn"))`

``import csv  ``
``def savingToDataframe(alllinks):``
  ``rows = []``
  ``fields = ["File_Name","Content","Category","Complete_Filename"]``
  ``for i in range(0, len(alllinks)):``
    ``Content = alllinks[i]``
    ``filename = "FileName_"+ str(i)``
    ``category = "tech"``
    ``Complete_Filename = filename``
    ``rows.append([filename, Content,category, Complete_Filename])``
  ``df = pd.DataFrame(rows, columns=fields)``
  ``print(df)``
  ``return df``

``df = savingToDataframe(alllinks)  ``

`df.head()`

_Output _

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/1.PNG)

`df.to_csv('dataset_file.csv', index=False)`

`#Assigning the column name to the dataset`

`import pandas as pd`

`fields = ["File_Name","Content","Category","Complete_Filename"]`

`df = pd.read_csv('dataset_file.csv', names=fields,header=0)`

`print(df)`

`df.head(6)`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/2.PNG)

`df.tail(10)`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/3.PNG)

`pip install vega==1.3`

## EDA Analysis

`#Importing libraries for EDA Analysis`

`import pandas as pd`

`import matplotlib.pyplot as plt`

`import pickle`

`import seaborn as sns`

`sns.set_style("whitegrid")`

`import altair as alt`

`# Code for hiding seaborn warnings`

`import warnings`

`warnings.filterwarnings("ignore")`

### Number of articles in each category

`#Creating bar chart from our dataset`

`bars = alt.Chart(df).mark_bar(size=50).encode(`
    `x=alt.X("Category"),`
    `y=alt.Y("count():Q", axis=alt.Axis(title='Number of articles')),`
    `tooltip=[alt.Tooltip('count()', title='Number of articles'), 'Category'],`
    `color='Category'`

`)`

`text = bars.mark_text(`
    `align='center',`
    `baseline='bottom',`
`).encode(`
    `text='count()'`
`)`

`(bars + text).interactive().properties(`
    `height=300, `
    `width=700,`
    `title = "Number of articles in each category",`
`)`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/4.PNG)

### Percentage of articles in each category

`df['id'] = 1`

`df2 = pd.DataFrame(df.groupby('Category').count()['id']).reset_index()`

`bars = alt.Chart(df2).mark_bar(size=50).encode(`
    `x=alt.X('Category'),`
    `y=alt.Y('PercentOfTotal:Q', axis=alt.Axis(format='.0%', title='% of Articles')),`
    `color='Category'`
`).transform_window(`
    `TotalArticles='sum(id)',`
    `frame=[None, None]`
`).transform_calculate(`
    `PercentOfTotal="datum.id / datum.TotalArticles"`
`)`

`text = bars.mark_text(`
    `align='center',`
    `baseline='bottom',`
    `#dx=5  # Nudges text to right so it doesn't appear on top of the bar`
`).encode(`
    `text=alt.Text('PercentOfTotal:Q', format='.1%')`
`)`

`(bars + text).interactive().properties(`
    `height=300, `
    `width=700,`
    `title = "% of articles in each category",`

### News length by catogery

`#displot showing the new length of the article`

`plt.figure(figsize=(12.8,6))`

`sns.distplot(df['News_length']).set_title('News length distribution');`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/5.PNG)

`#Calculating the statistics of the articles`

`df['News_length'].describe()`

`df_more10k = df[df['News_length'] > 10000]`

`len(df_more10k)`

**_Output:_** 5

`df_more10k['Content'].iloc[0]`

**_Output_**

 A self-driving car, also known as an autonomous vehicle (AV or auto), driverless car, or robo-car (robotic car),[1][2][3] is a vehicle that is capable of sensing its environment and moving safely with little or no human input.[4][5]Self-driving cars combine a variety of sensors to perceive their surroundings, such as radar, lidar, sonar, GPS, odometry and inertial measurement units.[1][4] Advanced control systems interpret sensory information to identify appropriate navigation paths, as well as obstacles and relevant signage.[4][6][7][8]Possible implementations of the technology include personal self-driving vehicles, shared robotaxis, connected vehicle platoons and long-distance trucking.[4] Several projects to develop a fully self-driving commercial car are in various stages of development. Waymo became the first service provider to offer robotaxi rides to the general public in a part of Phoenix, Arizona in 2020, while Tesla has said it will offer subscription-based "full self-drivin----

`plt.figure(figsize=(12.8,6))`

`sns.boxplot(data=df, x='Category', y='News_length', width=.5);`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/7.PNG)

`plt.figure(figsize=(12.8,6))`

`sns.boxplot(data=df_95, x='Category', y='News_length');`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/8.PNG)

`with open('News_dataset.pickle', 'wb') as output:`
    `pickle.dump(df, output)`

`with open('News_dataset.pickle', 'rb') as data:`
    `df = pickle.load(data)`

`df.head()`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/9.PNG)

## Feature Engineering

`import pickle`

`import pandas as pd`

`import re`

`import nltk`

`from nltk.corpus import stopwords`

`from nltk.stem import WordNetLemmatizer`

`from sklearn.feature_extraction.text import TfidfVectorizer`

`from sklearn.model_selection import train_test_split`

`from sklearn.feature_selection import chi2`

`import numpy as np`

`with open('News_dataset.pickle', 'rb') as data:`
    `df = pickle.load(data)`

`df.head()`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/10.PNG)

`#visualizing news sample content`

`df.loc[1]['Content']`

**_Output_**
 
Advanced Search See allHide authors and affiliationsEdited by Baruch Fischhoff, Carnegie Mellon University, Pittsburgh, PA, and approved November 1, 2018 (received for review April 3, 2018)Automated vehicles (AVs) already navigate US highways and those of many other nations around the world. Current questions about AVs do not now revolve around whether such technologies should or should not be implemented; they are already with us. Rather, such questions are more and more focused on how such technologies will impact evolving transportation systems, our social world, and the individuals who live within it and whether such systems ought to be fully automated or remain under some form of direct human control. More importantly, how will mobility itself change as these independent operational vehicles first share and then dominate our roadways? How will the public be kept apprised of their evolving capacities, and what will be the impact of science and the communication of scientific advance...

`#Text and Character Cleaning`

`# \r and \n`

`df['Content_Parsed_1'] = df['Content'].str.replace("\r", " ")`

`df['Content_Parsed_1'] = df['Content_Parsed_1'].str.replace("\n", " ")`

`df['Content_Parsed_1'] = df['Content_Parsed_1'].str.replace("    ", " ")`


`#" when quoting the text"`

`df['Content_Parsed_1'] = df['Content_Parsed_1'].str.replace('"', '')`


`# Lowercasing the text`

`df['Content_Parsed_2'] = df['Content_Parsed_1'].str.lower()`

`#getting rid of punctuation`

`punctuation_signs = list("?:!.,;")`

`df['Content_Parsed_3'] = df['Content_Parsed_2']`

`for punct_sign in punctuation_signs:`
    `df['Content_Parsed_3'] = df['Content_Parsed_3'].str.replace(punct_sign, '')`

`df['Content_Parsed_4'] = df['Content_Parsed_3'].str.replace("'s", "")`

`#Stemming and Lemmatization and `

`# Downloading punkt and wordnet from NLTK`

`nltk.download('punkt')`

`print("------------------------------------------------------------")`

`nltk.download('wordnet')`


`# Saving the lemmatizer into an object`

`wordnet_lemmatizer = WordNetLemmatizer()`

`for row in range(0, nrows):`
    
    `# Create an empty list containing lemmatized words`

    `lemmatized_list = []`
    
    `# Save the text and its words into an object`

    `text = df.loc[row]['Content_Parsed_4']`

    `text_words = text.split(" ")`

    `# Iterate through every word to lemmatize`

    `for word in text_words:`
        `lemmatized_list.append(wordnet_lemmatizer.lemmatize(word, pos="v"))`
        
    `# Join the list`

    `lemmatized_text = " ".join(lemmatized_list)`
    
    `# Append to the list containing the texts`

    `lemmatized_text_list.append(lemmatized_text)`

`df['Content_Parsed_5'] = lemmatized_text_list`

`# Downloading the stop words list`

`nltk.download('stopwords')`


`# Loading the stop words in english`

`stop_words = list(stopwords.words('english'))`


`stop_words[0:10]`

_Output_ ['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you', "you're"]


`df['Content_Parsed_6'] = df['Content_Parsed_5']`

`for stop_word in stop_words:`

    `regex_stopword = r"\b" + stop_word + r"\b"`
    `df['Content_Parsed_6'] = df['Content_Parsed_6'].str.replace(regex_stopword, '')`


`#We have some dobule/triple spaces between words because of the replacements. However, it's not a problem because we'll tokenize by the spaces later.`

`#As an example, we'll show an original news article and its modifications throughout the process:`

`df.loc[2]['Content']`

`df.loc[2]['Content_Parsed_1']`

`df.loc[2]['Content_Parsed_2']`

`df.loc[2]['Content_Parsed_3']`

`df.loc[2]['Content_Parsed_4']`

`df.loc[2]['Content_Parsed_5']`

`df.loc[2]['Content_Parsed_6']`

**_Output_** 


self-driving car (sometimes call  autonomous car  driverless car)   vehicle  use  combination  sensors cameras radar  artificial intelligence (ai)  travel  destinations without  human operator  qualify  fully autonomous  vehicle must  able  navigate without human intervention   predetermine destination  roads     adapt   usecompanies develop / test autonomous cars include audi bmw ford google general motor tesla volkswagen  volvo google test involve  fleet  self-driving cars -- include toyota prii   audi tt -- navigate  140000 miles  california streets  highwaysai technologies power self-driving car systems developers  self-driving cars use vast amount  data \xa0image recognition\xa0systems along \xa0machine learning\xa0\xa0neural network  build systems   drive autonomouslythe neural network identify pattern   data   feed   machine learn algorithms  data include image  cameras  self-driving cars    neural network learn  identify traffic light tree curb pedestrians street sign   part  ....

`df.head(1)`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/11.PNG)

`list_columns = ["File_Name", "Category", "Complete_Filename", "Content", "Content_Parsed_6"]`

`df = df[list_columns]`

`df = df.rename(columns={'Content_Parsed_6': 'Content_Parsed'})`

`df.head()`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/12.PNG)

`# Label coding`

`#We'll create a dictionary with the label codification:`

`category_codes = {`
    `'business': 0,`
    `'entertainment': 1,`
    `'politics': 2,`
    `'sport': 3,`
    `'tech': 4`
`}`

`# Category mapping`

`df['Category_Code'] = df['Category']`

`df = df.replace({'Category_Code':category_codes})`

`df.head()`

![](https://github.com/divyageethanjali/FeatureEngineering/blob/main/ICE%201/Images/13.PNG)

`#Train - test split`

`X_train, X_test, y_train, y_test = train_test_split(df['Content_Parsed'], `
                                                    `df['Category_Code'], `
                                                    `test_size=0.15, `
                                                    `random_state=2)`

``X_train.shape``
``X_test.shape``

`y_test.shape`

`# Parameter election`

`ngram_range = (1,2)`

`max_df = 10`

`min_df = 1.`

`max_features = 300`

`tfidf = TfidfVectorizer(encoding='utf-8',`
                        `ngram_range=ngram_range,`
                        `stop_words=None,`
                        `lowercase=False,`
                        `max_df=max_df,`
                        `min_df=min_df,`
                        `max_features=max_features,`
                        `norm='l2',`
                        `sublinear_tf=True)`
                        
`features_train = tfidf.fit_transform(X_train).toarray()`

`labels_train = y_train`

`print(features_train.shape)`

`features_test = tfidf.transform(X_test).toarray()`

`labels_test = y_test`

`print(features_test.shape)`

`from sklearn.feature_selection import chi2`

`import numpy as np`

`for Product, category_id in sorted(category_codes.items()):`
    `features_chi2 = chi2(features_train, labels_train == category_id)`
    `indices = np.argsort(features_chi2[0])`
    `feature_names = np.array(tfidf.get_feature_names())[indices]`
    `unigrams = [v for v in feature_names if len(v.split(' ')) == 1]`
    `bigrams = [v for v in feature_names if len(v.split(' ')) == 2]`
    `print("# '{}' category:".format(Product))`
    `print("  . Most correlated unigrams:\n. {}".format('\n. '.join(unigrams[-5:])))`
    `print("  . Most correlated bigrams:\n. {}".format('\n. '.join(bigrams[-2:])))`
    `print("")`

`bigrams`

`# X_train`

`with open('X_train.pickle', 'wb') as output:`
    `pickle.dump(X_train, output)`
    
`# X_test    `

`with open('X_test.pickle', 'wb') as output:`
    `pickle.dump(X_test, output)`
    
`# y_train`

`with open('y_train.pickle', 'wb') as output:`
    `pickle.dump(y_train, output)`
    
`# y_test`

`with open('y_test.pickle', 'wb') as output:`
    `pickle.dump(y_test, output)`
    
`# df`

`with open('df.pickle', 'wb') as output:`
    `pickle.dump(df, output)`
    
`# features_train`

`with open('features_train.pickle', 'wb') as output:`
    `pickle.dump(features_train, output)`

`# labels_train`

`with open('labels_train.pickle', 'wb') as output:`
    `pickle.dump(labels_train, output)`

`# features_test`

`with open('features_test.pickle', 'wb') as output:`
    `pickle.dump(features_test, output)`

`# labels_test`

`with open('labels_test.pickle', 'wb') as output:`
    `pickle.dump(labels_test, output)`
    
`# TF-IDF object`

`with open('tfidf.pickle', 'wb') as output:`
    `pickle.dump(tfidf, output)`



