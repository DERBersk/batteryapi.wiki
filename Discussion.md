After the project solution was presented, it is now relevant to reflect on the problems and objectives described in the beginning and whether these are sufficiently addressed.

- **Centralize data aggregation for supplier management:** The “Supplier Management” Tab of our solution addresses this issue and provides an interface to manage and interactively explore supplier data. The connection to external systems like the WHS or other ERP equivalents enables data aggregation across systems, leading to minimal manual labor being involved in maintaining up-to-date supplier data in our system. Our system further allows users to request new data from suppliers by sending them an individual link where they can maintain their price and emission data for the respective catalog items. This ensures the continuous maintenance for supplier-provided data while it further reduces the manual workload involved in managing data-aggregation across so many data sources.

- **Enable integration of SC processes for risk management:** Risk management plays a central part in our solution, with details of the respective indices discussed earlier. These calculated indices allow users of our solution to make quick decisions, without needing to evaluate all details in a time-consuming manner. While our solution already provides scientifically backed indices, it is also easily extendable should future users desire calculations for their specific need. These indices can then be combined with the data aggregation capabilities and Order Optimization to embed various supply chain processes for user companies. The current system is of course limited in the variability of supported supply-chain processes, as there is currently no option to individually define custom workflows.

- **Provide real-time monitoring and recommendation systems:** To understand material demands in real-time is a big challenge. Our software project offers both the opportunity of seeing future (material) production demands pulled from the MES in a dynamic dashboard and optimizing order strategy according to different optimization priorities. It is currently not possible to define a weighted mix of indices, this should however be implementable with very low efforts should demand call for it. The current approach does also not take into account advantages of bulk ordering which can be implemented as well.  
  Besides the order optimization, other indices also reflect current macro- and micro trends for suppliers which are shown in the presented map view. These supplier specific indices allow users to quickly judge aspects relevant for future supplier-relationship decisions according to reliability- and geopolitical indices, allowing real-time intelligence without manual labor or assessments needed.

- **Support sustainable practices and meet environmental objectives:** With the introduction of sustainability indices and the requirements for product-emission data, taking sustainability goals into account becomes easy. Based on communication with our project-partner Fraunhofer FFB, we are assuming emission data to be provided to us by the respective product suppliers. Our project then leverages this data to calculate the sustainability of their products and can optimize ordering decision for the lowest emissions, in order to reduce Co2 footprints and hit sustainability goals defined by our users.

Our proposed solution addresses all of the originally defined objectives and allows future users to leverage existing data sources- and connection to extrapolate new insights and make informed ordering decisions. The maturity of our proposed features varies, with our architecture offering the opportunity to implement new features easily.

----
## Limitations & Future Outlook
Throughout the development process of the tool, our greatest challenge was the limited availability of abundant and relevant data. This hindered our ability to implement features such as demand forecasting, as we lacked historical data and faced a general absence of necessary information.  Integrating the solution with existing WMS and MES is also a complex task and a major limitation to overcome in the future. Due to time constraints, some advanced features have been delayed for future implementation. Below are the features that we kept as concepts for future implementation:

* **Risk indexing for all countries:** We need to identify suitable data sources to incorporate the country risk index for many countries currently unavailable in our tool. For instance, the country risk index for most African nations is missing in our tool. Since we will be adding new suppliers from various countries in the future, it is essential to assess the country risk index for all the missing countries.

* **Price scaling:** Currently, there is only one active price for materials offered by a specific supplier. In reality, bulk orders (wholesale prices) are often cheaper than smaller orders (Chen et al., 2007). We recommend to implement a feature that displays different active prices based on the order amount for each supplier-material connection. This can be integrated with optimal order heuristic and supplier selection processes.

* **Unit conversion:** Currently, our tool provides material amounts in a fixed unit specific to each material. In the future, we suggest to introduce a unit conversion table to allow for easy conversion of units for each material. This will enable us to use different units for different applications of the tool. For example, in product composition where we may use small quantities of a specific material, one needs to display the amount in small units. On the other hand, in order quantity, we may need to use kilograms or tons as the unit for materials, especially for bulk amounts.

* **Project Calendar:** This feature will enhance project visibility and facilitate a thorough understanding and analysis of project-related data and production plans, ultimately leading to better production management. The feature provides an easy interface for accessing projects through a calendar and editing produced products.

* **Optimal Order Amount:** This feature will help recommend the optimal order quantity. The economic order quantity (EOQ) is used to determine the optimal order quantity (Harris, 1913). EOQ is calculated using the formula: 

$$
EOQ=\sqrt{\frac{2DS}{H}}
$$ 

where, ($D$) is the annual demand in units, ($S$) is the ordering cost per order, and ($H$) is the annual holding cost per unit. If the Economic Order Quantity (EOQ) is smaller than the minimum order quantity, it is recommended to place the minimum order.

With additional time, adequate budget, and abundant relevant data, we would have realized these features. But having those constraints, we focused on achieving a stable version with all base functionalities, rather than more included features.

**References:**

* Chen, X., Sim, M., Simchi-Levi, D., & Sun, P. (2007). Risk aversion in inventory management. Operations Research, 55(5), 828-842. https://doi.org/10.1287/opre.1070.0427.
* Harris, F. W. (1913). How many parts to make at once. Factory: The Magazine of Management, 10(2), 135-136, 152.