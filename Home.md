# Enhancing Guest Experience through Data‐Driven Journey Mapping and Analysis
## Project Overview
A guest's experience in a theme park is a dominant factor in defining the success of a company in the theme park industry. Factors that contribute to the quality of the experiences include the theming of the park, quality of the attractions and crowd management (Pikkemaat et al, 2007).

This project aims to enhance the guest experience in Universal Studios Singapore (USS) by improving guest satisfaction while increasing revenue and operational efficiency. 

As satisfaction directly impacts the loyalty and likelihood of repeat visits of the guests (Klara, 2014), a memorable experience can encourage guests to have a positive association with the theme park. As such, guests may choose to spend more in the theme park knowing that the money spent is well worth the experience. Guests may also share their positive experiences with others and recommend USS, attracting new visitors and further driving revenue. However, a negative experience may instead lead to frustration, negative online reviews, and possibly lost revenue. There is hence a need to effectively manage resources and handle guest pain points to mitigate the negative guest experience. 

USS generally receives mixed sentiments towards its attractions and given its spatial limitations, USS can't upscale into the size and extent of Universal theme parks elsewhere. With these constraints, enhancing guest experiences through alternative means is therefore essential for USS to maintain a competitive edge and stay profitable and successful as the world’s smallest Universal theme park in a highly competitive industry. 

## Our 10 business questions

### 1. Key Factors Influencing Guest Satisfaction
* **Data Collection**: We used the Net Promoter Score (NPS) and Customer Satisfaction Score (CSAT) on our Survey results to measure loyalty and satisfaction. While these usually relate to a 10-point scale, our 7-point scale still provides a balanced middle ground between too few response options (5-point) and too many (10-point), thus generating meaningful data without overwhelming respondents with too many choices.
* **Key Insight**: visitors to USS are unlikely to revisit. Furthermore, while customers are satisfied with staff, cleanliness, facilities, navigation and attractions, customers are unsatisfied with their experiences with queue-times, costs and the current solution to wait-times(express pass).
* **Business Impact**:
  * Dissatisfaction with queue times and costs mean that customers are deterred from visiting again or encouraging others to visit. 
  * The business should focus on addressing crowd management and cost perception issues to retain and attract visitors.

### 2. Guest Segmentation
* **Data and Analysis**: We used guest demographics and behavioural attributes to build a model predicting spender type using Random Forest. As our survey responses are low, variance is a major concern in this prediction problem, hence ensemble methods like Random Forest helps reduce the variance. The top 5 influential features of spender type were preferred ride intensity, age, gender, frequency of visit and monthly income. 
* **Key Insight**: Guests who are adults and visit theme parks fewer than once every year who prefer medium and high intensity rides are more likely to be high spenders. We have defined high spenders as guests who spend the most money on merchandise. 
* **Business Impact**: 
  * To increase revenue, the business should focus on strategies to entice high spenders to visit their theme park more frequently.

### 3. Guest Journey Patterns
* **Data and Analysis**: Sequence analysis was conducted on guest navigation patterns through comparing the order of zones visited throughout their day. Data is segmented based on guests’ ride intensity preferences to identify any distinct movement characteristics in USS.
* **Key Insight**: There are strong relations in the varying ride intensity preferences and the guests’ choice of exploration in USS throughout their day. This opens opportunities for personalised experiences in the park based on their interests. Guests also tend to congregate in 1-2 zones in the middle of their day. Crowd levels will be expected to surge in these zones mid-day, resulting in long wait times for attractions.
* **Business Impact**:
   * Look into further developing their mobile application to enhance guest experiences by providing personalised systems, such as attraction filters or recommended itineraries based on interests
   * Consider placing game booths near crowded attractions as a form of crowd dispersal and entertainment to keep guests engaged and reduce perceived wait time, while generating additional revenue.

### 4. Impact of Marketing Strategies on Guest Behaviour
* **Data and Analysis**: We classified USS’ Instagram posts into different marketing categories and evaluated their engagement metrics. We supplemented it with survey responses on guests' marketing preferences and visit motivations.
* **Key Insight**: Discounts, bundles, and special offers (deals_promotions) are the most effective marketing strategies. The most common reason for visiting among rare, traveller and moderate visitors is to spend time with family and friends (social). Marketing strategies that emphasise exclusive experiences have the highest engagement, and higher engagement on them and family_friendly posts suggests that marketing strategies have attracted more guests interested in premium and family-oriented experiences recently. Additionally, engagement is higher from July to October. 
![Screenshot 2025-03-26 185319](https://github.com/user-attachments/assets/39fe2e30-9c7c-4067-bd93-72c3014d83c9)
* **Business Impact**: 
  * Offer group discounts, which capitalise on the growing demand for family-oriented experiences and align with the main motivation for visiting, while leveraging reduced prices as the most enticing marketing strategy.
  * Host high-value experiences from July to October to encourage increased spending.

### 5. External Factors and Guest Segmentation
* **Data and Analysis**: We analysed external factors affecting ride wait times using data on wait durations, tourist demographics, weather, and holidays.
* **Key Insight**: Wait times and tourist numbers peak in February and July, aligning with winter and summer breaks in China. Chinese tourists, Singapore’s top spenders and largest visitor group (STB, 2024), drive these spikes. July sees more younger tourists who prefer higher intensity rides. Rainy days lead to lower wait times and a shift toward lower intensity rides.
* **Business Impact**:
  * With lower intensity rides, it correlates to higher propensity to spend on merchandise and transport.
  * Dry days see a higher proportion of spending on F&B. 
  * A focus on Chinese tourists’ propensity to spend during the peak periods would aid in an increase in revenue. 
  * Lower allocation of manpower during rainy days allows for saving operation costs.

### 6. Demand Prediction for Attractions and Services
* **Data and Analysis**: We used real-world average ride wait time data (Dec 2023–Feb 2025), weather readings, and event data to build a predictive model for wait times at USS. To expand historical coverage, we generated synthetic wait time data (2017–Nov 2022) using a supervised learning approach trained on real-world data.
* **Key Insights**: Our finalized model achieved strong performance (RMSE: 2.48, R²: 0.915). Wait times from the previous 1–3 days were the most predictive features, while weather and event data had lower importance, highlighting the time-sensitive nature of demand.
* **Business Impact**:
  * Improves staff and resource planning through accurate daily demand forecasts; can be extended to intraday ride-level predictions.
  * Enables integration with workforce optimization tools to dynamically adjust staffing, reduce wait times, and enhance guest experience.
  * Methodology is adaptable to other demand-related variables, supporting broader operational forecasting across the park.

### 7. Optimisation of Attraction Layouts and Schedules
* **Data and Analysis**: We analysed visitor wait times and spending behavior, and decided to focus on reducing perceived rather than actual queue times due to the difficulty of moving ride infrastructures. Food ordering and merchandise purchasing behaviors were also evaluated to streamline guest experiences as queues can significantly deter visitor purchases (Omnico, 2018).
* **Key Insight**: Reducing perceived wait times (Blumenfeld, 2022) without altering physical infrastructure proves profitable since prolonged wait times drive increased Fast Pass sales (Hernandez-Maskivker et al., 2016) and higher spending on food and merchandise while maintaining consumer satisfaction. Encouraging online ordering for food (Florida, 2024) and merchandise reduces friction caused by physical queues, thus boosting sales opportunities. 
* **Business Impact**:
  * Offer interactive entertainment during peak queue times to significantly reduce perceived waiting.
  * Encourage online ordering to bypass physical queues, directly addressing the issue that queues deter purchases.
  * Strategically position merchandise shops near dining areas and integrate merchandise suggestions within online ordering platforms, creating seamless purchasing opportunities.

### 8. Resource Allocation for Demand Variability
* **Data and Analysis**: We analysed hourly and monthly wait time trends alongside survey data on guest preferences, queue satisfaction, and perceived staff adequacy. Regular operations and seasonal events were segmented to assess fluctuations in guest flow and service expectations. An optimisation model was also built to allocate staff dynamically across the day based on forecasted demand.
* **Key Insight**: Visitor traffic typically peaks between 11am-3pm on regular days, with extended surges during special events like Halloween. While guests rated staff as friendly and adequate, queue satisfaction remained low, suggesting staff deployment doesn't align with demand patterns. Our model reinforced this by allocating peak coverage hours that diverged from uniform scheduling.
* **Business Impact**:
  * Cross-train staff for flexible roles and deploy floating staff based on model-driven forecasts, improving coverage during surges without increasing headcount
  * Use kiosks to reduce reliance on F&B manpower (Wendover, 2024), lowering operational costs
  * Hire part-timers during peak periods to offer support without long-term commitments

### 9. Predicting Guest Complaints and Service Recovery
* **Data and Analysis**: We did sentiment analysis using VADER and identified pre-determined high-risk keywords based on negative reviews in Google and TripAdvisor data. We crafted a standardized risk rating and corresponding risk label (low, medium, high). We used machine learning models such as logistics regression, decision tree and ensemble techniques to build our prediction model. We evaluated the models’ performance using metrics such as accuracy, precision and recall with cross-validation.
* **Key Insight**: Unsatisfactory review is strongly linked to the following factors: Long wait times, expensive tickets and passes and technical faults, which supports our survey results. We were able to implement a model that performed great based on our performance metrics. We could expand this model to a live feedback system to capture timely feedback and execute actions to prevent more high-risk interactions.
* **Business Impact**: 
  * Allow USS management to quickly detect potential issues in the theme park and devise immediate action to resolve the situation. 
  * Optimize staff allocation during high traffic periods and improve staff reaction time to incidents likely to negatively affect guest experience. 
  * Guests will be able to give immediate feedback and notice to USS staff when they face issues or potential risks during their time in USS
  * Improve overall guest satisfaction and trust in USS operations and encourage more guests to return to USS with a greater sense of safety.

### 10. IoT Data Integration for Experience Optimization
* **Data and Analysis**: We did sentiment analysis using VADER on the review data of USS from TripAdvisor to identify common praises and complaints. Then, we did competitor analysis to explore how IoT can be potentially used to improve operations and satisfaction.
* **Key insights**: Guest satisfaction is tied to the following factors: Queues, Cost, and Ride experiences. IoT is currently used in areas such as guest tracking (Cogniteq, 2022),  queue management (Wavetec, 2025.) and personalized advertisements. 
* **Business Impact**: 
  * Guest tracking allows businesses to better understand traffic flow within the park, helping businesses to better predict and allocate resources. (Franco et al., 2024) According to queue theory, poor queue management could cost businesses due to customers’ perceived trade-offs. As customers get frustrated, they are less likely to spend and return. 
  * Personalized advertisements nudge guests toward purchases by offering timely, relevant promotions, enhancing both spending and satisfaction. Beyond sales, they help sell the overall experience, making visits more engaging and memorable (Reena & Udita, 2020)

## Insights and Business Impact

Our analysis identified key insights critical to USS operations and revenue potential. First, crowd management emerged as the primary concern significantly affecting guest satisfaction. Lengthy queues negatively impact guest experiences, spending behaviors and overall satisfaction levels. Thereby highlighting the urgency of implementing an effective queue system such that perceived queue time decreases. 

Secondly, visitor cost perceptions are notably negative, which could be attributed to guests’ high expectations of the theme park experience. This could impact guest loyalty and their likelihood to return. Implementing attractive bundle deals and establishing robust loyalty programs could significantly improve guests' perceived value, which can encourage repeat visitation and increase spending.

Lastly, wait-time prediction analysis emphasized the greater predictive value of historical data compared to external factors like weather and special events. Leveraging this insight can significantly enhance staffing efficiency, optimize resource allocation, and reduce operational costs, ultimately driving better overall operational performance and improving guest satisfaction.

## Recommendations
USS can consider the following recommendations:

**Improvements to the USS Mobile Application**

USS can look into utilising its mobile application more as a way to establish the park’s connection with its guests by targeting the following aspects:
* Personalisation
  * Provide recommendations of attractions in USS based on guests’ interests
  * In-app discounts to encourage spending in the park
* Crowd Management
  * Issue Standby Passes for timed entry to stagger crowds during peak periods
  * Personalised advertisements to entice guests into less crowded attractions 

**Operational Improvements**

USS can also work on managing operational inefficiencies through:
* Use of Prediction Models 
  * Develop robust frameworks for demand prediction
  * Utilize demand prediction in optimising the allocation of manpower to meet operational demands in the park
* Dynamic Staff Deployment
  * Cross-train staff for floating personnel during high crowd movements due to environmental factors
  * Reduce the turnover time for responding to live feedback or complaints and service recovery
* Streamlining Services
  * Implement self-service kiosks at dining outlets to reduce operational costs

## Conclusion and Next Steps

In conclusion, the aforementioned recommendations and insights are crucial in enhancing guest satisfaction and operational efficiency, increasing USS’s profitability.

However, due to the limitations of the data that we were able to obtain, there might be some behaviour that is not documented/supported by data. Our next steps are to expand IoT integrations for real-time data collection and continuously capture live guest feedback. Addressing current data limitations, particularly through extensive real-world data collection, will allow USS to make informed, agile decisions and ensure long-term competitiveness in the theme park industry and profitability. 

USS can also consider investing time and resources into developing the current mobile application into a more interactive and informative version, which brings greater utility. Features that could be added include guest location tracking, mobile games and real-time weather updates. Such implementation provides guests with entertainment and valuable information, which improves guests' experience and makes them feel valued.

## References
Pikkemaat, Birgit & Schuckert, Markus. (2007). Success factors of theme parks - An exploratory study. Tourism. 55. 197-208. 

Klara, K. M. (2014). Importance and impact of guest satisfaction. AgEcon Search. https://ageconsearch.umn.edu/record/210472?ln=en&v=pdf 

“The $2.1 Billion Mcdonald’s Machine,” Wendover Productions (2024) https://www.youtube.com/watch?v=BKX6EhDrgqQ 

Omnico. (2018, June 26). 75% of US theme park visitors won’t buy food and beverage if there are queues finds omnico. PR Newswire: press release distribution, targeting, monitoring and marketing. https://www.prnewswire.com/news-releases/75-of-us-theme-park-visitors-wont-buy-food-and-beverage-if-there-are-queues-finds-omnico-664140953.html

Blumenfeld, J. (2022, February 15). Attraction wait times skewer perceived value. Arival. https://arival.travel/article/attraction-waiting-times-skewer-perceived-value/

Hernandez-Maskivker, G., Ryan, G., & a del Mar Pàmies, M. (2016). Waiting Times At Theme Parks: How Managers Interpret Waiting. TOURISMOS: AN INTERNATIONAL MULTIDISCIPLINARY JOURNAL OF TOURISM, 11(4), 158–184.

Florida, U. of S. (2024). Digital food ordering drives increased indulgence and spending, USF Study reveals. Welcome to the University of South Florida. https://www.usf.edu/news/2024/digital-food-ordering-drives-increased-indulgence-and-spending-usf-study-reveals.aspx

Singapore Tourism Board (STB). (2024, February 4). Singapore Achieves Historical High in Tourism Receipts in 2024. Singapore Achieves Historical High in Tourism Receipts in 2024. Retrieved March 22, 2025, from https://www.stb.gov.sg/about-stb/media-publications/media-centre/singapore-achieves-historical-high-in-tourism-receipts-in-2024

IoT in hospitality: How hotels and their guests benefit from these solutions. (n.d.).
[https://www.cogniteq.com/blog/iot-hospitality-how-hotels-and-their-guests-benefit-these-solutios](https://www.cogniteq.com/blog/iot-hospitality-how-hotels-and-their-guests-benefit-these-solutions) 

Franco, I. N., Foronda-Robles, C., Rollán, F., & Canales, P. (2024). Tracking tourist flows through Wi-Fi sensor technology in Seville. In Springer proceedings in business and economics (pp. 15–24). https://doi.org/10.1007/978-3-031-52607-7_2 

Zhou, R., & Soman, D. (2003). Looking back: exploring the psychology of queuing and the effect of the number of people behind. Journal of Consumer Research, 29(4), 517–530. https://doi.org/10.1086/346247 

Wavetec. (2025, January 31). How improper queue management affects financial results. Wavetec. https://www.wavetec.com/blog/queue-management/how-improper-queue-management-affects-financial-results/ 


ArcherPoint. (2024, September 3). How theme and amusement parks can Increase revenue and Customer satisfaction. https://archerpoint.com/increase-revenue-and-customer-satisfaction-at-theme-parks/ 

Reena, M., & Udita, K. (2020). Impact of personalized social media advertisements on consumer purchase intention. Annals of Dunarea De Jos University of Galati Fascicle I Economics and Applied Informatics, 26(2), 15–24. https://doi.org/10.35219/eai15840409101 

Godovykh, M., Milman, A., & Tasci, A. D. A. (2019). Theme park experience: Factors
explaining amount of pleasure from a visit, time allocation for activities, perceived value,
queuing quality, satisfaction, and loyalty. Journal of Tourism and Leisure Studies, 4(2), 1-21.
