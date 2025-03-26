# Subgroup A: Customer Segmentation and Behaviour Analysis

## 1. How can we segment customers effectively based on their banking behaviour and preferences?
**Data and Analysis:** To segment customers, we leveraged K-Means and Hierarchical Clustering to group people with similar profiles and characteristics. For existing customers, we included their transaction history and digital usage patterns to refine our segmentation. 

**Key Insight:** Both K-Means and Hierarchical Clustering produced four clusters for new customers, while existing customers formed three clusters. Hierarchical Clustering was chosen for both new and existing customers due to its clearer separation, better interpretability, and slight robustness to outliers.

**Business Impact:** Since each customer segment has unique goals, we can better tailor marketing campaigns and products accordingly to attract customers and retain existing ones. This helps to drive customer engagement and ROI. For the rest of the project, we will use the cluster with 3 segments (existing customers).



## 2. What factors are most strongly correlated with customer engagement in marketing campaigns?
![Figure A2.1: Comparison of Conversion Rate across all product types](https://i.imgur.com/pQiG7fF.jpeg)
<p align="center">
Figure A2.1: Comparison of Conversion Rate across all product types
</p>

**Data and Analysis:** We assessed engagement metrics (conversion, open, and click-through rates) across four key factors: channel, product type, day of the week, and customer clusters. Beyond evaluating these factors individually, their combined impact was also analysed to gain deeper insights into engagement patterns.

**Key Insight:** Channels and product type have the strongest influence on engagement. SMS campaigns see peak conversions on Mondays, while Mobile App Notifications generate higher open and click-through rates on Thursdays. Mortgage and Savings Accounts campaigns lead in conversions.

**Business Impact:** To maximise efficiency, banks should prioritise SMS campaigns on Mondays for higher conversions and mobile notifications on Thursday for engagement. As for products, Mortgage and Savings Accounts should be marketing priorities. We should also emphasise channel and product-focused engagement efforts more than cluster-based and day-specific strategies.



## 3. How do customer behaviours vary across different segments?
![Figure A3.1: Comparison of Product Usage across Clusters](https://i.imgur.com/ylWUgEL.jpeg)
<p align="center">
Figure A3.1: Comparison of Product Usage across Clusters
</p>

**Data and Analysis:** We used data visualisation to analyse product usage, transaction history, and digital engagement across customer segments.

**Key Insight:** Conservative savers, the segment with the highest average age, exhibited low investment engagement. High-value customers had the highest transaction volumes, credit card usage, mortgage adoption, and investment engagement, with the longest digital sessions. Everyday spenders, the largest segment, actively used credit cards with moderate financial engagement and preferred app over mobile.

**Business Impact:** For conservative savers, we recommend retirement-focused, low-risk investments with personalised advice to build trust. For high-value customers, offering wealth-building premium services like exclusive credit card perks, personalised investment opportunities and digital services can increase adoption of high-value services. Lastly, for everyday spenders, targeted credit card promotions like cashback can boost transaction volumes and optimising mobile platforms to improve engagement.



## 4. What are the key performance indicators (KPIs) for assessing the success of marketing campaigns?
![Figure A4.1: Comparison of Total Profit and Customer Lifetime Value (CLV) Across Marketing Campaigns](https://i.imgur.com/LyetAgJ.jpeg)
<p align="center">
Figure A4.1: Comparison of Total Profit and Customer Lifetime Value (CLV) Across Marketing Campaigns
</p>

**Data and Analysis:** To evaluate campaign performance, we developed metrics such as engagement score, conversion rate, total profit, and customer lifetime value (CLV) from each campaign. We then used cluster and correlation matrix to identify patterns. 

**Key Insight:** From Figure A4.1, Wealth Management for Retired returned the highest profit, while Credit Card Campaign for Young Professionals achieved the highest average CLV, but showed lower profit. Correlation analysis revealed that average CLV is weakly correlated with total profit (0.16%), indicating lower volume or higher campaign costs. Engagement score has an even lower correlation of 0.006%, showing resource inefficiencies. 

**Business Impact:** Banks should prioritise targeting high CLV segments over pure engagement, and aim to reduce high campaign costs where necessary. Campaigns with high engagement but low conversions may require investigation into engagement metrics to see where they are inadequate. Redirecting resources into higher performing campaigns with stronger profits or CLV can likely improve ROI.



## 5. How could real-time segmentation enhance the accuracy of our marketing campaigns?
**Data and Analysis:** To personalise bank campaigns in real time, we used Incremental PCA, which updates insights without re-processing all customers. This helped capture key traits of new customers efficiently. For segmentation, we applied BIRCH, a fast and scalable clustering model that groups new customers into the right segments as they arrive.

**Key Insight:** With these fast and memory-efficient algorithms to handle segmentation, we could effectively personalise marketing efforts to the preferences of each customer and address their individual needs in real-time at a relatively low maintenance cost.

**Business Impact:** By providing tailored marketing experiences to customers, we can allocate advertising resources more efficiently while reducing marketing fatigue, increasing customer satisfaction. In fast-changing industries like banking, this offers banks a competitive advantage to offering promotions and minimising churn.

<br/>

# Subgroup B: Personalisation and Campaign Optimisation

## 1. How can we predict individual customer preferences and needs for marketing purposes?
**Data and Analysis:** We analysed customer demographics, spending habits, and product ownership. We used the Apriori algorithm to identify frequently purchased product combinations. We then built a model to estimate the likelihood of customers adopting new products by using a specialised Random Forest approach and fine-tuning it for the best results.

**Key Insight:** The analysis identified strong cross-product relationships, such as personal loans with credit cards, or savings accounts with credit cards. Customers possessing credit cards tend to adopt a personal loan or savings account, highlighting key cross-selling opportunities. Although overall accuracy was low due to class imbalance, F1 scores offered a more reliable evaluation. The model predicted key products like credit cards and savings accounts with F1 scores over 90%, showing strong performance.

**Business Impact:** Implementing a recommendation system based on these insights allows the bank to deliver personalised product offers, increasing adoption rates and customer satisfaction while enhancing CLV and revenue growth.



## 2. What strategies can we implement to optimise marketing campaigns in real-time?
**Data and Analysis:** Our analysis revealed that some customers were not receptive to various advertising platforms such as direct mail, email, SMS or push notifications, so we created an algorithm to identify the best advertising platform for existing customers based on their real-time digital usage patterns and advertisement delivery rates. 

**Key Insight:** Among all instances of customers who received advertising campaigns through various channels, 100% of customers were not receptive to direct mail, 2% were not receptive to email, 7.9% of customers were not receptive to mobile app notifications while 0.7% of customers were not receptive to SMS. 

**Business Impact:** It is more cost-effective to market to customers through their preferred advertising channels instead of all marketing channels, especially if advertisements are recurring. Customers will feel less advertisement fatigue, resulting in better engagement and conversion rates.



## 3. How can we measure and maximise the return on investment (ROI) for personalised marketing efforts?
**Data and Analysis:** We used historical campaign data and engineered features like CLV and ROI to build a predictive model. Given the small dataset, we chose Gradient Boosting Regressor, which improves predictions by learning from mistakes. We fine-tuned the model using GridSearchCV to enhance performance.

**Key Insight:** Campaign cost, conversion rate and CLV were the three strongest predictors of ROI. Campaigns successfully targeting high-value customers consistently yielded higher returns compared to others.

**Business Impact:** Banks can focus on high-value customers and high-performing products. Predicting the impact of campaigns and reallocating budget accordingly allows for streamlining efforts on underperforming segments.



## 4. How can we balance personalisation with cost-effectiveness in marketing campaigns?
**Data and Analysis:** Each campaign was personalised based on customer segmentation clusters, recommended product, and campaign type. A personalisation score was assigned using these three factors, and ROI was used as a measure of cost-effectiveness. Correlation analysis and scatter plots were used to evaluate the relationship between personalisation score and ROI across different segments and campaign types.

**Key Insight:** Higher personalisation scores generally led to higher ROI, but this trend is not always consistent. Notably, young professionals exhibited the strongest correlation between personalisation and ROI.

**Business Impact:** Prioritising high-correlation segments (e.g., young professionals) by offering personalised products (e.g., Wealth Management) paired with targeted campaigns (e.g., Mobile App Notifications) for these segments, while reducing personalisation for segments with weaker ROI-personalisation correlations increases cost-effectiveness.



## 5. How can we use machine learning to predict and mitigate customer churn?
**Data and Analysis:** We deployed Logistic Regression to predict how likely a customer will churn using details from their profiles. Customer churn was forecasted using customer transaction recency and our new customer segmentation. Factors like customer engagement recency and their overall account behaviour were major predictors.

**Key Insight:** Customers who have not interacted with the bank for extended periods of time were more likely to churn, indicating that account activity is a strong predictor. A critical point of more than 180 days of inactivity was indicative of high risk of churning.

**Business Impact:** Identified at-risk customers will receive targeted promotions of new products, promoting engagement with the bank’s services. This minimises the likelihood of at-risk customers from churning.