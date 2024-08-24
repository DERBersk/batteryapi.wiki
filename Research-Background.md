# Sustainability Index
The environmental impact is a critical concern in evaluating the sustainability of supply chains. A comprehensive assessment of the environmental impact across the life cycle of a supply chain, from manufacturing to distribution, is essential for understanding its sustainability. Typically, individual environmental impact categories are aggregated to determine which supply chain performs better in terms of specific environmental criteria. However, this approach faces significant challenges:

1. **Simultaneous Trends:** Different environmental impact categories can exhibit both increasing and decreasing trends simultaneously for the same product, making comparisons complex (Islam, Ponnambalam, & Lam, 2016).

1. **Measurement Units:** Each impact category is measured in different units, complicating the aggregation of these impacts into a single comparable metric (Bare, 2014).

According to Sikdar (2009), this kind of problem can be stated as comparing various multi-dimensional choices, and using a numerical value can help in decision-making (Sikdar, 2009). Therefore, a quantifiable indicator is necessary. This indicator should encapsulate all impact categories for a single product into a single index, simplifying comparison across different supply chains during decision-making.
For instance, sourcing raw materials from a remote mining site might result in higher transportation emissions. However, if this site uses more sustainable practices, such as utilizing renewable energy for mining operations, the overall environmental impact could be lower compared to a closer site with less sustainable practices (Llamas-Orozco et al., 2023).


### **Aggregated Index Computation Methods**

Various aggregated index computation methods have been reported in the literature. To compare different manufacturing processes of the same product, Sikdar (2009) defined an aggregated metric measuring the relative distance of each process to a predetermined reference process. This distance was defined by the geometric mean of the factor indicators normalized by those of the reference process. This index works well when all indicators are environmental degrading or positive indicators but suffers when any indicators assume zero or negative values (Sikdar et al., 2012).

On the other hand, a simple Euclidean distance is also erroneous because it ignores the effect of positive and negative differences between two processes and is not suitable when different indicators have different units (Sikdar, 2009)]. To solve this problem, Sikdar et al. (2012) compute a sustainability index by adapting the transformation of reference points to the option with the minimum value and then utilizing the normalized Euclidean distance. This method preserves the same ordering as the geometric mean formula by choosing different reference points, although the values of the indices differ.

Similarly, the Canberra distance utilized by Brandi et al. (2014) offers another method. However, this index is not invariant under translational operation (dos Santos & Brandi, 2015). Therefore, it was modified into the zCanberra distance, which is invariant under translational operation and is meaningful when all the indicators are ratio scale. However, this method does not preserve the ratio invariance among normalized indicators in the case of interval scale data (temperature: Celsius, Fahrenheit).

Olinto (2014) proposes the vector space theory for comparing the sustainability index of various manufacturing processes. This method provides a normed linear space via simple normalization and the ordinary Euclidean metric. This theory treats positive and negative indicators alike and represents the physical system faithfully. The normalization transformation utilized in vector space theory is a true representation of the original dataset (Olinto, 2014). The ratio found after this normalization preserves meaningfulness for both ratio scale and interval scale datasets. Furthermore, the aggregate sustainability indices defined by the norms of linear spaces are robust. This method is universal to the extent that different processes assessed separately and defined by similar indicators are comparable.

### **Green Value of a Supply Chain**

The proposed solution is the Green Value of a supply chain, a single index computed using a function based on life cycle assessment (LCA) and vector space theories. This function allows for a comprehensive and comparable assessment of environmental sustainability across various supply chains (Islam, Ponnambalam, & Lam, 2016).

### **Function Description**

The Sustainability Indicator Function calculates the Green Value by aggregating different environmental impact categories into a single index. This function leverages vector space theories to normalize and combine the impacts, considering the unique measurement units of each category.

### **Steps in the Function:**

1. **Data Collection:** Gather data on various environmental impact categories across the supply chain's life cycle stages (manufacturing, distribution, etc.).

2. **Normalization:** Normalize the data to account for different units of measurement, converting them into a common scale.

3. **Vector Space Aggregation:** Apply vector space theories to combine the normalized data into a single vector representation.

4. **Index Calculation:** Compute the Green Value index from the aggregated vector, providing a quantifiable measure of the supply chain's overall environmental impact.

### **Example Calculation**

Consider a supply chain for battery production. Environmental impact categories include carbon emissions (kg CO2), water usage (liters), and energy consumption (kWh). The specific data collected for a particular stage in the supply chain are as follows:

Carbon Emissions: $1,200$ kg CO2  
Water Usage: $15,000$ liters  
Energy Consumption: $10,000$ kWh

#### **Step 1: Normalization**

Let's assume the maximum observed values for these categories across all supply chains are:

Carbon Emissions: $2,000$ kg CO2  
Water Usage: $20,000$ liters  
Energy Consumption: $15,000$ kWh

* Normalize each category by dividing the specific value by the maximum observed value:

Normalized Carbon Emissions: $\frac{1,200}{2,000} = 0.6$  
Normalized Water Usage: $\frac{15,000}{20,000} = 0.75$  
Normalized Energy Consumption: $\frac{10,000}{15,000} = 0.67$

#### **Step 2: Vector Space Aggregation**

* Aggregate the normalized values into a vector:

Vector Representation: $(0.6, 0.75, 0.67)$

#### **Step 3: Index Calculation**

* Square each normalized value: For the given example, square the normalized values of carbon emissions $(0.6)$, water usage $(0.75)$, and energy consumption $(0.67)$. In this case: $0.36$, $0.5625$, and $0.4489$ respectively.

* Sum the squared values: Add the squared values together to get the total sum.  
Total sum = $0.36 + 0.5625 + 0.4489 = 1.3714$

* Take the square root of the sum: Finally, calculate the square root of the total sum to get the Green Value index which is $1.17$.  
This index value $(1.17)$ represents the overall environmental impact of this battery supply chain. Lower Green Value indices indicate more sustainable supply chains, while higher values indicate greater environmental impact.


**References:**

* Bare, J. (2014). Development of impact assessment methodologies for environmental sustainability. Clean Technologies and Environmental Policy, 16(5), 681-690. doi:10.1007/s10098-013-0685-4.
* Brandi, H. S., Daroda, R. J., & Olinto, A. C. (2014). The use of the Canberra metrics to aggregate metrics to sustainability. Clean Technologies and Environmental Policy, 16(5), 911-920. doi:10.1007/s10098-013-0693-4
* Islam, S., Ponnambalam, S. G., & Lam, H. L. (2016). A novel framework for analyzing the green value of food supply chain based on life cycle assessment. Clean Technologies and Environmental Policy, 18(5), 1351–1364. doi:10.1007/s10098-016-1153-7
* Llamas-Orozco, J. A., Meng, F., Walker, G. S., Abdul-Manan, A. F. N., MacLean, H. L., Posen, I. D., McKechnie, J., & Amon, C. H. (2023). Estimating the environmental impacts of global lithium-ion battery supply chain: A temporal, geographical, and technological perspective. PNAS Nexus, 2(1), 1357-1373. doi:10.1093/pnasnexus/pgad361.
* Olinto, A. C. (2014). Vector space theory of sustainability assessment of industrial processes. Clean Technologies and Environmental Policy, 16(8), 1815-1820. doi:10.1007/s10098-014-0728-0
* Sikdar, S. K. (2009). On aggregating multiple indicators into a single metric for sustainability. Clean Technologies and Environmental Policy, 11(2), 157-161. doi:10.1007/s10098-008-0175-2
* Sikdar, S. K., Sengupta, D., & Harten, P. (2012). More on aggregating multiple indicators into a single index for sustainability analyses. Clean Technologies and Environmental Policy, 14(5), 765-773. doi:10.1007/s10098-011-0456-3

# Reliability Index

Among the many priorities companies focus on, optimizing processes with suppliers is of paramount importance (Pečený et al. 2020). This focus is particularly significant for achieving high performance levels and securing a competitive advantage in the marketplace (García-Alcaraz et al. 2021). Intense competition compels companies to operate in unpredictable environments, often encountering significant risks (Mensah and Merkuryev 2014). When these risks materialize, they can have detrimental effects on an organization’s supply chain (SC), leading to reduced profitability and the erosion of competitive advantages (Mensah and Merkuryev 2014). In recent years, the study of risk, vulnerability, and resilience in supply chains has gained prominence due to the increasing frequency of disruptions caused by geopolitical tensions and natural disasters, such as the Covid-19 pandemic (Rahman et al. 2022; Biedermann and Kotzab 2021; Elleuch et al. 2016). 

Resilience and vulnerability are closely linked concepts in supply chain management (Elleuch et al. 2016). Recently, research on vulnerability and resilience has gained traction, though there is still no universally agreed-upon definition of the supply chain (Elleuch et al. 2016; Soni et al. 2014). A commonly accepted view defines resilience as a system's ability to continue functioning during a major disruption and to recover by either returning to its original state or transitioning to a new, more desirable state (Biedermann and Kotzab 2021; Elleuch et al. 2016; Soni et al. 2014; Christopher and Peck 2004). Moreover, Dickel et al. (2023) emphasize that disruptions can be either short-term or long-term. Resilience plays a critical role in assessing how vulnerable a company’s system is (Elleuch et al. 2016). 

To effectively mitigate supply chain disruptions caused by vulnerabilities, companies must adopt strategies to identify these vulnerabilities and enhance their supply chain resilience. Failing to do so could compromise their ability to maintain performance and regain stability in the face of challenges (Dickel et al. 2023; Elleuch et al. 2016). 

Assessing supplier reliability is crucial for building resilience because reliable suppliers help ensure the continuous flow of goods and services, even in the face of disruptions. When a supplier is dependable, it reduces the risk of supply chain interruptions, which can stem from various factors like natural disasters, economic instability, or political turmoil (Christopher et al 2004). Reliable suppliers are more likely to have contingency plans in place, such as alternative sourcing strategies or robust inventory management, which contribute to the overall resilience of the supply chain. By ensuring supplier reliability, businesses can maintain their operations during unexpected events, avoid costly delays, and sustain customer satisfaction (Christopher et al 2004). 

The deviation from target is a critical metric used to assess the reliability of a supplier's delivery performance used by companies such as SAP (SAP Help Portal 2024). This measure specifically evaluates how closely a supplier's actual delivery dates align with the agreed-upon target delivery dates. By analyzing this deviation, companies can gain valuable insights into the consistency and predictability of their suppliers, which are essential for maintaining an efficient and resilient supply chain. The deviation from target is typically aggregated over multiple deliveries to provide a comprehensive view of a supplier’s performance over time. 

The calculation of the deviation from target can be done by following four steps. First, the Total Number of Historical Orders is needed. This is the total number of orders placed with the supplier over the period being evaluated. Secondly, the Number of On-Time Deliveries by the specific supplier is needed. This represents the count of deliveries that met the agreed-upon target date. Thirdly, the company which is assessing its suppliers needs to set a target. This is the target proportion of deliveries that are expected to be on time. It is usually set by the company as a performance benchmark. Finally, the values are being inserted into the formula below resulting in the deviation from target. 

$$
Deviation from Target = (\frac{Number of On Time Deliveries}{Total Number of Historical Orders})-Defined Target
$$

If the result is positive, it indicates that the supplier's on-time delivery performance exceeds the defined target. If the result equals zero, it means that the supplier's on-time delivery performance exactly matches the defined target. If the deviation from target is negative, it means that the supplier's on-time delivery performance falls short of the defined target. This indicates that the supplier is not meeting the expected standard for on-time deliveries. 

As an example we can assume that our company made $100$ orders in the past month which of $90$ where delivered on-time. The defined target by our company equals $95%$. The calculation for assessing the supplier reliability index based on the deviation from target would be: 

$$
Deviation from Target = (\frac{90}{100})-0.95 = 0.90 - 0.95 = -0.05
$$ 

In this case, the deviation from target is $-0.05$, meaning the supplier's on-time delivery rate is $5%$ below the defined target of $95%$. This negative result suggests that the supplier is underperforming in terms of delivering on time. 

**References:**
* Biedermann, Lukas; Kotzab, Herbert (2021): Supply Chain Risk Management und Supply Chain Resilienz. In WIST 50 (4), pp. 4–12. DOI: 10.15358/0340-1650-2021-4-4. 

* Christopher, Martin; Peck, Helen (2004): Building the Resilient Supply Chain. In The International Journal of Logistics Management 15 (2), pp. 1–14. DOI: 10.1108/09574090410700275. 
* Pečený, Lumír; Meško, Pavol; Kampf, Rudolf; Gašparík, Jozef (2020): Optimisation in Transport and Logistic Processes. In Transportation Research Procedia 44, pp. 15–22. DOI: 10.1016/j.trpro.2020.02.003. 

* Dickel, Kilian; Juraschek, Max; Herrmann, Christoph (2023): Transition to a resilient and sustainable energy supply system: Decision support for manufacturing companies. In Procedia CIRP 120, pp. 589–594. DOI: 10.1016/j.procir.2023.09.043. 

* Elleuch, H.; Dafaoui, E.; Elmhamedi, A.; Chabchoub, H. (2016): Resilience and Vulnerability in Supply Chain: Literature review. In IFAC-PapersOnLine 49 (12), pp. 1448–1453. DOI: 10.1016/j.ifacol.2016.07.775. 

* García-Alcaraz, Jorge Luis; Díaz-Reza, José Roberto; Flor Montalvo, Francisco Javier; Jiménez-Macías, Emilio; Blanco-Fernández, Julio; Javierre Lardies, Carlos Francisco (2021): Effects of information sharing, decision synchronization and goal congruence on SC performance. In Computers & Industrial Engineering 162, p. 107744. DOI: 10.1016/j.cie.2021.107744. 

* Mensah, Peter; Merkuryev, Yuri (2014): Developing a Resilient Supply Chain. In Procedia - Social and Behavioral Sciences 110, pp. 309–319. DOI: 10.1016/j.sbspro.2013.12.875. 

* Rahman, Towfique; Paul, Sanjoy Kumar; Shukla, Nagesh; Agarwal, Renu; Taghikhah, Firouzeh (2022): Supply chain resilience initiatives and strategies: A systematic review. In Computers & Industrial Engineering 170, p. 108317. DOI: 10.1016/j.cie.2022.108317. 

* SAP Help Portal. (2024). Retrieved August 24, 2024, from https://help.sap.com/docs/BI_CONTENT_747/45e4eda3753c458ead20c81f77c55921/9daa865342bc3d58e10000000a174cb4.html?locale=en-US&version=7.47.20

# Geopolitical Risk Index

A select few nations have an excess of the resources that are essential to the manufacturing of batteries. Many of these are prone to diplomatic conflicts or political turmoil.China, Australia and Chile are the biggest players in lithium extraction. China also holds a dominant position in chemical manufacturing and refining of lithium, monopolizing the lithium market. Over-reliance on China for lithium poses a serious supply chain concern, given the on-going trade conflict between the US and China (Cai Fang. Economics of pandemic: Weathering the storm and restoring growth, 2021). 

The future market environment is also becoming increasingly volatile due to the geopolitical tensions between China and Taiwan. Battery manufacturers need to closely monitor the evolving trade relations between the USA and China. The abrupt escalation of geopolitical tension or trade disputes has the potential to disrupt established supply chains through trade limitations. For instance, the trade restrictions imposed on Russia following the Russia-Ukraine conflict are expected to impact the supply chain of nickel, which is essential for lithium-ion and electric vehicle batteries. Russia currently holds a 10% share of the global nickel market (https://kpmg.com/us/en/articles/2022/impacts-russia-ukraine-war-supply-chains.html). 

The supply chain for critical minerals, particularly those concentrated in a small number of nations, is susceptible to disruptions triggered by political shifts and changes in mining regulations. When key minerals are heavily concentrated in a few nations, such as lithium for LI-ION batteries, the risk to the supply chain is heightened. One method of determining the concentration of lithium in the global supply chain is through the use of the HHI (Herfindahl-Hirschman Index) (Habib et al., 2016). Political instability measured by world governance indicators, can cause supply disruptions in nations with abundant battery resources, by adversely affecting the nation's capability to sustain its mining output (Kaufmann et al., 2010). 

GPR is associated with wars, terrorism, and any tensions among states and political actors, the threat realization, and the escalation of adverse events that affect the peaceful course of international relations. We Measure adverse geopolitical events and associated risks based on a tally of newspaper articles covering geopolitical tensions based on regularly updated keywords (e.g. trade war, economic sanctions, economic restrictions, terrorism, etc). We count the number of articles containing these keywords over a given period (typically monthly). The frequency of articles is used to gauge the level of geopolitical risk at different times. The Caldara and Iacoviello GPR index is determined through an automated text search of the digital archives of 10 prominent newspapers: Chicago Tribune, the Daily Telegraph, Financial Times, The Globe and Mail, The Guardian, the Los Angeles Times, The New York Times, USA Today, The Wall Street Journal, and The Washington Post. To calculate the index, Caldara and Iacoviello tally the number of articles pertaining to adverse geopolitical events in each newspaper for each month, as a proportion of the total number of news articles (Caldara et. al., 2022). Below is the formula to calculate Geopolitical risk based on this approach:

$$
GPR \propto \frac{G}{\mu}
$$

Where, $G$ is articles mentioning adverse Geopoliticial events and $\mu$ is total number of articles.

The data regarding GPR has been updated and is available for download at the beginning of each month. The monthly data include the country-specific GPR indexes (https://www.matteoiacoviello.com/gpr.htm).

**References:**

* Cai, F. (2021). Economics of pandemic: Weathering the storm and restoring growth. Routledge.
* Caldara, D., & Iacoviello, M. (2022). Measuring Geopolitical Risk. American Economic Review, 112(4), 1194-1225.
* Caldara, D., & Iacoviello, M. (n.d.). Geopolitical risk. Retrieved August 23, 2024, from https://www.matteoiacoviello.com/gpr.htm
* Habib, K., Hamelin, L., & Wenzel, H. (2016). A dynamic perspective of the geopolitical supply risk of metals. Journal of Cleaner Production, 133, 850-858. https://doi.org/10.1016/j.jclepro.2016.05.118
* Kaufmann, D., Kraay, A., & Mastruzzi, M. (2010). The Worldwide Governance Indicators: Methodology and analytical issues. World Bank Policy Research Working Paper, No. 5430. The World Bank. https://doi.org/10.1596/1813-9450-5430
* KPMG. (2022). Impacts of the Russia-Ukraine war on supply chains. KPMG. https://kpmg.com/us/en/articles/2022/impacts-russia-ukraine-war-supply-chains.html




# Optimal Order Planning

Effective order planning is essential for maintaining a well-functioning supply chain, particularly in industries with high demand variability and complex supplier networks (Choi et al., 2022). The optimal order planning process is designed to streamline procurement operations by calculating the most efficient order quantities while considering multiple strategic factors such as price, lead time, sustainability, and risk.

**Algorithm Foundation**

The optimal order planning process implemented in this project is grounded in a heuristic approach, specifically the Network Heuristic method, which has been adapted to the unique requirements of battery production. Heuristic methods like this are often employed in complex supply chain scenarios due to their ability to provide robust solutions under uncertainty (Yavari & Geraeli, 2019). The algorithm operates on a weekly basis, adjusting to the dynamic nature of supply and demand over a rolling five-week period. This method ensures that the procurement process remains responsive to changing conditions and can adapt to fluctuations in material availability and production schedules.

**Key Steps in the Algorithm**

1. **Strategy Determination**: The algorithm begins by determining the most appropriate strategy for supplier selection for each material. This strategy could prioritize factors such as sustainability, risk minimization, cost efficiency, or lead time reduction. The choice of strategy is critical as it directly influences supplier selection and, ultimately, the overall efficiency and effectiveness of the supply chain.

2. **Supplier Selection**: Once the strategy is set, the algorithm selects the supplier that best aligns with the chosen criteria. For instance, if sustainability is prioritized, the supplier with the highest sustainability index will be selected. Similarly, if cost is the focus, the supplier offering the lowest price will be chosen.

3. **Demand Calculation**: The algorithm calculates the total material demand by forecasting future requirements and adding a safety stock buffer. This step ensures that the organization maintains sufficient inventory to meet production needs without overstocking, which could lead to increased holding costs.

4. **Order Recommendation**: The algorithm compares the forecasted demand with current stock levels. If the available stock is insufficient to meet the upcoming demand, the algorithm calculates the minimum order quantity necessary to cover the shortfall, ensuring that production schedules are not disrupted.

5. **Output Generation**: Finally, the algorithm generates a list of recommended orders, detailing the required quantities and the selected suppliers. This output provides actionable insights for procurement teams, allowing them to place orders that align with the organization’s strategic objectives.

**Data Requirements**

The effectiveness of the optimal order planning algorithm relies heavily on accurate and comprehensive data. Key data inputs include current inventory levels, safety stock requirements, supplier attributes (such as sustainability and risk indices), current pricing, lead times, and forecasted demand. The integration of these data points allows the algorithm to make informed decisions that optimize procurement operations.

**Conclusion**

The optimal order planning algorithm developed in this project represents a significant advancement in procurement strategy. By incorporating a heuristic approach tailored to the specific needs of battery production, the algorithm not only improves operational efficiency but also supports strategic goals related to sustainability, risk management, and cost optimization. This implementation is a critical step toward developing a more resilient and responsive supply chain capable of adapting to the evolving demands of the battery industry.

**References:**

* Choi, S.-B., Dey, B. K., Kim, S. J., & Sarkar, B. (2022). Intelligent servicing strategy for an online-to-offline (O2O) supply chain under demand variability and controllable lead time. RAIRO-Operations Research, 56, 1623-1653.
* Yavari, M., & Geraeli, M. (2019). Heuristic method for robust optimization model for green closed-loop supply chain network design of perishable goods. Journal of Cleaner Production, 226, 282-305.
