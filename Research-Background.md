# Sustainability Index
The environmental impact is a critical concern in evaluating the sustainability of supply chains. A comprehensive assessment of the environmental impact across the life cycle of a supply chain, from manufacturing to distribution, is essential for understanding its sustainability. Typically, individual environmental impact categories are aggregated to determine which supply chain performs better in terms of specific environmental criteria. However, this approach faces significant challenges:

1. Simultaneous Trends: Different environmental impact categories can exhibit both increasing and decreasing trends simultaneously for the same product, making comparisons complex (Islam, Ponnambalam, & Lam, 2016).

1. Measurement Units: Each impact category is measured in different units, complicating the aggregation of these impacts into a single comparable metric (Bare, 2014).

According to Sikdar (2009), this kind of problem can be stated as comparing various multi-dimensional choices, and using a numerical value can help in decision-making (Sikdar, 2009). Therefore, a quantifiable indicator is necessary. This indicator should encapsulate all impact categories for a single product into a single index, simplifying comparison across different supply chains during decision-making.

**Aggregated Index Computation Methods**

Various aggregated index computation methods have been reported in the literature. To compare different manufacturing processes of the same product, Sikdar (2009) defined an aggregated metric measuring the relative distance of each process to a predetermined reference process. This distance was defined by the geometric mean of the factor indicators normalized by those of the reference process. This index works well when all indicators are environmental degrading or positive indicators but suffers when any indicators assume zero or negative values (Sikdar et al., 2012).

On the other hand, a simple Euclidean distance is also erroneous because it ignores the effect of positive and negative differences between two processes and is not suitable when different indicators have different units (Sikdar, 2009)]. To solve this problem, Sikdar et al. (2012) compute a sustainability index by adapting the transformation of reference points to the option with the minimum value and then utilizing the normalized Euclidean distance. This method preserves the same ordering as the geometric mean formula by choosing different reference points, although the values of the indices differ.

Similarly, the Canberra distance utilized by Brandi et al. (2014) offers another method. However, this index is not invariant under translational operation (dos Santos & Brandi, 2015). Therefore, it was modified into the zCanberra distance, which is invariant under translational operation and is meaningful when all the indicators are ratio scale. However, this method does not preserve the ratio invariance among normalized indicators in the case of interval scale data (temperature: Celsius, Fahrenheit).

Olinto (2014) proposes the vector space theory for comparing the sustainability index of various manufacturing processes. This method provides a normed linear space via simple normalization and the ordinary Euclidean metric. This theory treats positive and negative indicators alike and represents the physical system faithfully. The normalization transformation utilized in vector space theory is a true representation of the original dataset (Olinto, 2015). The ratio found after this normalization preserves meaningfulness for both ratio scale and interval scale datasets. Furthermore, the aggregate sustainability indices defined by the norms of linear spaces are robust. This method is universal to the extent that different processes assessed separately and defined by similar indicators are comparable.

**Green Value of a Supply Chain**

The proposed solution is the Green Value of a supply chain, a single index computed using a function based on life cycle assessment (LCA) and vector space theories. This function allows for a comprehensive and comparable assessment of environmental sustainability across various supply chains (Islam, Ponnambalam, & Lam, 2016).

**Function Description**

The Sustainability Indicator Function calculates the Green Value by aggregating different environmental impact categories into a single index. This function leverages vector space theories to normalize and combine the impacts, considering the unique measurement units of each category.

**Steps in the Function:**

1. Data Collection: Gather data on various environmental impact categories across the supply chain's life cycle stages (manufacturing, distribution, etc.).

2. Normalization: Normalize the data to account for different units of measurement, converting them into a common scale.

3. Vector Space Aggregation: Apply vector space theories to combine the normalized data into a single vector representation.

4. Index Calculation: Compute the Green Value index from the aggregated vector, providing a quantifiable measure of the supply chain's overall environmental impact.

**Example Calculation**

Consider a supply chain for battery production. Environmental impact categories include carbon emissions (kg CO2), water usage (liters), and energy consumption (kWh). The function will:

1. Collect data for each category at different life cycle stages.

2. Normalize the data (e.g., converting each impact to a percentage of its maximum observed value).

3. Aggregate the normalized values using vector space techniques to form a single vector.

4. Calculate the Green Value index from the vector, which can then be used to compare the environmental sustainability of different supply chains.

For instance, sourcing raw materials from a remote mining site might result in higher transportation emissions. However, if this site uses more sustainable practices, such as utilizing renewable energy for mining operations, the overall environmental impact could be lower compared to a closer site with less sustainable practices (Llamas-Orozco et al., 2023).

References:
Bare, J. (2014). Development of impact assessment methodologies for environmental sustainability. Clean Technologies and Environmental Policy, 16(5), 681-690. doi:10.1007/s10098-013-0685-4.

Islam, S., Ponnambalam, S. G., & Lam, H. L. (2016). A novel framework for analyzing the green value of food supply chain based on life cycle assessment. Clean Technologies and Environmental Policy, 18(5), 1351–1364. doi:10.1007/s10098-016-1153-7

Llamas-Orozco, J. A., Meng, F., Walker, G. S., Abdul-Manan, A. F. N., MacLean, H. L., Posen, I. D., McKechnie, J., & Amon, C. H. (2023). Estimating the environmental impacts of global lithium-ion battery supply chain: A temporal, geographical, and technological perspective. PNAS Nexus, 2(1), 1357-1373. doi:10.1093/pnasnexus/pgad361.

Sikdar, S. K. (2009). On aggregating multiple indicators into a single metric for sustainability. Clean Technologies and Environmental Policy, 11(2), 157-161. doi:10.1007/s10098-008-0175-2

Sikdar, S. K., Sengupta, D., & Harten, P. (2012). More on aggregating multiple indicators into a single index for sustainability analyses. Clean Technologies and Environmental Policy, 14(5), 765-773. doi:10.1007/s10098-011-0456-3

Brandi, H. S., Daroda, R. J., & Olinto, A. C. (2014). The use of the Canberra metrics to aggregate metrics to sustainability. Clean Technologies and Environmental Policy, 16(5), 911-920. doi:10.1007/s10098-013-0693-4

Olinto, A. C. (2014). Vector space theory of sustainability assessment of industrial processes. Clean Technologies and Environmental Policy, 16(8), 1815-1820. doi:10.1007/s10098-014-0728-0



# Reliability Index
# Geopolitical Risk Index

A select few nations have an excess of the resources that are essential to the manufacturing of batteries. Many of these are prone to diplomatic conflicts or political turmoil.China, Australia and Chile are the biggest players in lithium extraction. China also holds a dominant position in chemical manufacturing and refining of lithium, monopolizing the lithium market. Over-reliance on China for lithium poses a serious supply chain concern, given the on-going trade conflict between the US and China (Cai Fang. Economics of pandemic: Weathering the storm and restoring growth, 2021). The future market environment is also becoming increasingly volatile due to the geopolitical tensions between China and Taiwan. The battery manufacturers have to keep a close eye on new developments in the trade relations between two nations. The abrupt escalation of geopolitical tension or trade disputes has the potential to disrupt established supply chains through trade limitations. For instance, the trade restrictions imposed on Russia following the Russia-Ukraine conflict are expected to impact the supply chain of nickel, which is essential for lithium-ion and electric vehicle batteries. Russia currently holds a 10% share of the global nickel market (https://kpmg.com/us/en/articles/2022/impacts-russia-ukraine-war-supply- chains.html). The supply chain for critical minerals, particularly those concentrated in a small number of nations, is susceptible to disruptions due to political changes and mining regulations. When key minerals are heavily concentrated in a few nations, such as lithium for LI-ION batteries, the risk to the supply chain is heightened. One method of determining the concentration of lithium in the global supply chain is through the use of the HHI (Herfindahl-Hirschman Index) (Habib et al., 2016). Political instability measured by world governance indicators, can cause supply disruptions in nations with abundant battery resources, by adversely affecting the nation's capability to sustain its mining output (Kaufmann et al., 2010). GPR is associated with wars, terrorism, and any tensions among states and political actors, the threat realization, and the escalation of adverse events that affect the peaceful course of international relations (Caldara et. al., 2022). We Measure adverse geopolitical events and associated risks based on a tally of newspaper articles covering geopolitical tensions based on regularly updated keywords (e.g. trade war, economic sanctions, economic restrictions, terrorism, etc).

![](https://github.com/DERBersk/batteryapi/blob/main/wiki_images/GPR.JPG)

G is articles mentioning adverse geopoliticial events and U is total number of articles

References:

Caldara, D., & Iacoviello, M. (2022). Measuring Geopolitical Risk. American Economic Review, 112(4), 1194-1225.

Cai, F. (2021). Economics of pandemic: Weathering the storm and restoring growth. Routledge.

KPMG. (2022). Impacts of the Russia-Ukraine war on supply chains. KPMG. https://kpmg.com/us/en/articles/2022/impacts-russia-ukraine-war-supply-chains.html

Habib, K., Hamelin, L., & Wenzel, H. (2016). A dynamic perspective of the geopolitical supply risk of metals. Journal of Cleaner Production, 133, 850-858. https://doi.org/10.1016/j.jclepro.2016.05.118

Kaufmann, D., Kraay, A., & Mastruzzi, M. (2010). The Worldwide Governance Indicators: Methodology and analytical issues. World Bank Policy Research Working Paper, No. 5430. The World Bank. https://doi.org/10.1596/1813-9450-5430




# Optimal Order Planning