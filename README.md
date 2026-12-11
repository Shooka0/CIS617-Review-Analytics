Description of the Business:  
Bally’s Casino, a gaming and entertainment establishment located in Kansas City, Missouri. Services include  slot machines and table games, dining and other entertainment services. No adjoining hotel. The project aims to understand customer sentiment and opinions by identifying main operational concerns. 

Review Dataset:
The dataset consists of 1,910 written Google reviews extracted using Apify. Bally’s Casino had an overall Google rating of 3.6 stars and approximately 7,000 total reviews at the time of data collection. The dataset includes written customer feedback, numerical star ratings and review dates. Google Colab and Python were used to process and analyse the data.

Executive Summary:
This project applied several text analytics techniques to 1,910 Google reviews of Bally’s Casino in Kansas City to understand customer experiences, identify recurring concerns and provide actionable business recommendations.
The first stage involved exploratory data analysis and Bag of Words. The reviews were cleaned by removing punctuation, clarifying grammar, capitalisation and the addition of many stop words. The analysis revealed that five-star and one-star ratings were the most frequent, suggesting contrasting customer experiences. Word frequency analysis identified gaming machines, winnings and bonuses as recurring subjects of customer feedback such as cleanliness and staff feedback.
Named Entity Recognition (NER) was subsequently applied to identify references to organisations, locations and other named entities. This technique can support competitive benchmarking and help Bally’s understand how customers discuss its brand and competitors.
VADER sentiment analysis was used to evaluate positive, negative, neutral and compound sentiment. The mean compound score of 0.351 indicated generally positive customer sentiment. However, discrepancies between written sentiment and numerical star ratings demonstrated that star ratings alone may overlook customer dissatisfaction.
TF-IDF and LDA were applied to identify important words and recurring themes. Two primary themes were identified: Food and Games, and Staff and Service. These findings can help management prioritise operational improvements and better understand the different aspects of customer experiences.
TextRank and Pegasus were used to compare extractive and abstractive text summarization techniques. These methods allow management to process large volumes of customer feedback efficiently without manually reading individual reviews.
Finally, Retrieval-Augmented Generation (RAG) was implemented to retrieve relevant customer reviews and generate responses to specific business questions. This technique can support management decision-making by providing accessible, evidence-based insights into customer experiences.

Integration of Text Analytics and Statistical Analysis:
VADER sentiment analysis was combined with numerical star ratings using Spearman correlation. The correlation coefficient of 0.49 demonstrated a moderate positive relationship between written sentiment and star ratings.
However, some four- and five-star reviews contained negative sentiment. Vader cannot comprehend sarcasm. Many outliers were evidence of this. Combining both analytical methods allows Bally’s Casino to identify customer dissatisfaction that numerical ratings alone may overlook. 

Conclusion and Recommendations:
The findings demonstrate that text analytics can provide Bally’s Casino with a more comprehensive understanding of customer satisfaction. Although overall customer sentiment was positive, the analysis identified opportunities to improve operational performance and customer experiences.
Based on the findings, Bally’s Casino should implement the following operational steps:
-Improve employee training and customer service procedures.
-Conduct regular facility and restroom cleanliness inspections.
-Monitor gaming machine maintenance and investigate recurring gaming-related concerns.
-Maintain and improve positively reviewed dining and entertainment services.
-Investigate discrepancies between numerical star ratings and written customer sentiment.
-Implement continuous sentiment analysis and topic modeling to monitor emerging customer concerns.
-Incorporate automated text summarization and RAG into management reporting and decision-making processes. 
