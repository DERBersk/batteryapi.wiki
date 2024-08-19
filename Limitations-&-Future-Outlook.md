Throughout the development process of the tool, our greatest challenge was the limited availability of abundant and relevant data. This hindered our ability to implement features such as demand forecasting, as we lacked historical data and faced a general absence of necessary information.  Integrating the solution with existing WMS and MES is also a complex task and a major limitation to overcome in the future. Due to time constraints, some advanced features have been delayed for future implementation. Below are the features that we kept for future implementation:

**Risk indexing for all countries:** We need to identify suitable data sources to incorporate the country risk index for many countries that are currently not available in our tool. For instance, the country risk index for African nations is missing in our tool. Since we will be adding new suppliers from various countries in the future, it is essential to assess the country risk index for all the missing countries.

**Price scaling:** Currently, there is only one active price for materials offered by a specific supplier. In reality, bulk orders (wholesale prices) are always lower compared to smaller orders. We aim to implement a feature that displays different active prices based on the order amount for each supplier-material connection. This will be integrated with optimal order heuristic and supplier selection processes.

**Unit conversion:** Currently, our tool provides material amounts in a fixed unit specific to each material. In the future, we plan to introduce a unit conversion table to allow for easy conversion of units for each material. This will enable us to use different units for different applications of the tool. For example, in product composition where we may use small quantities of a specific material, we would need to display the amount in milligrams. On the other hand, in order quantity, we may need to use kilograms or tons as the unit for materials, especially for bulk amounts.

**Project Calendar:** This feature will enhance project visibility and facilitate a thorough understanding and analysis of project-related data and production plans, ultimately leading to better production management. The feature provides an easy interface for accessing projects through a calendar and editing produced products.

**Optimal Order Amount:** This feature will help recommend the optimal order quantity. The economic order quantity (EOQ) is used to determine the optimal order quantity. EOQ is calculated using the formula below:

<div align="center">

![EOQ Formula](https://latex.codecogs.com/svg.image?EOQ=\sqrt{\frac{2DS}{H}})

</div>

where (D) is the annual demand in units, (S) is the ordering cost per order, and (H) is the annual holding cost per unit. If the Economic Order Quantity (EOQ) is smaller than the minimum order quantity, it is recommended to place the minimum order.

With additional time, adequate budget, and abundant relevant data, we aim to realize these features in the future.

               

