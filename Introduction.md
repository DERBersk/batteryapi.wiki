# Motivation

The rapid transition to electric vehicles (EVs) and the corresponding rise in battery demand underscore the critical need for advanced supply chain management in the battery industry. With EV sales projected to increase from 10.5 million in 2022 to 27 million by 2026, representing an annual growth rate of over 26% (BloombergNEF, 2023), and 75% of cars expected to be electric by 2040, the demand for lithium-ion batteries (LIBs) is set to skyrocket. This growth is fueled by significant investments in battery technology, estimated at $23.5 billion annually between 2023 and 2030, highlighting the strategic importance of efficient battery production processes.

However, the complexity of battery production presents substantial challenges, particularly in supply chain coordination and integration. These challenges are compounded by the need to advance environmental and social objectives, such as reducing carbon emissions and ensuring sustainable resource use. Current research in supplier selection often neglects these critical factors, leading to inefficiencies and gaps in meeting sustainability targets (Saputro et al., 2022). Moreover, the data requirements for managing such a complex supply chain are significant, as highlighted by the need for a digital battery passport that provides transparency across the value chain (Berger et al., 2023).

Fraunhofer, a leading research organization, is at the forefront of expanding its battery production capabilities to meet this growing demand. However, the organization’s current reliance on manual processes, particularly the extensive use of Excel for procurement planning, has resulted in significant inefficiencies and risks. These manual methods are not only time-consuming but also prone to errors, and they lack the ability to handle the complex, dynamic nature of modern supply chains. This issue is not unique to Fraunhofer but is also observed in other contexts, such as disaster operations management, where similar inefficiencies and risks are noted (Hu et al., 2022).

Given the anticipated increase in production scale, Fraunhofer requires a more sophisticated approach to supplier selection and order management. The need for centralized data aggregation and smart decision-making tools is paramount to improving efficiency, reducing costs, and meeting both environmental and operational goals. Addressing these needs aligns with the broader trend of integrating sustainability into logistics and supply chain management, as seen in humanitarian relief logistics, where sustainable models are crucial for pre- and post-disaster management (Boostani et al., 2021). This project aims to develop an intelligent tool for supplier management and order recommendation that integrates real-time data, supports sustainability objectives, and is adaptable to Fraunhofer’s expanding infrastructure.

**References:**

* Berger, K., Baumgartner, R. J., Weinzerl, M., Bachler, J., Preston, K., & Schöggl, J.-P. (2023). Data requirements and availabilities for a digital battery passport – A value chain actor perspective. Cleaner Production Letters, 4, 100032. https://doi.org/10.1016/j.clpl.2023.100032
* BloombergNEF. (2023). BNEF Electric Vehicle Outlook 2023. Bloomberg Finance L.P.
* Boostani, A., Jolai, F., & Bozorgi-Amiri, A. (2021). Designing a sustainable humanitarian relief logistics model in pre-and postdisaster management. International Journal of Sustainable Transportation, 15(8), 604-620.
* Hu, S., Dong, Z. S., & Lev, B. (2022). Supplier selection in disaster operations management: Review and research gap identification. Socio-Economic Planning Sciences, 82, 101302. https://doi.org/10.1016/j.seps.2022.101302
* Saputro, T. E., Figueira, G., & Almada-Lobo, B. (2022). A comprehensive framework and literature review of supplier selection under different purchasing strategies. Computers & Industrial Engineering, 167, 108010. https://doi.org/10.1016/j.cie.2022.108010


# Problem Formulation

In an era where technological advancements are driving operational efficiencies across industries, the current reliance on manual processes, particularly the use of Excel spreadsheets, poses significant challenges for Fraunhofer's battery procurement processes. This reliance not only results in inefficiencies but also introduces a substantial risk of errors, undermining the effectiveness of procurement strategies. Research has shown that manual data handling can lead to significant operational inefficiencies and increased risks of errors, particularly in sectors where precision and reliability are critical (Vieira et al., 2020). The limitations of existing systems, particularly their inability to facilitate real-time data sharing and collaboration across Fraunhofer's multiple offices, further increase these challenges. As Fraunhofer seeks to expand its battery production capabilities, the shortcomings of these manual processes become more pronounced, highlighting the critical need for a robust, integrated supply chain management system.

Moreover, while some Fraunhofer offices have adopted alternative ERP tools such as SAP, these systems often fall short of meeting the specific requirements of the battery sector. Traditional ERP systems like SAP are designed for broader industrial applications and often lack the flexibility required to accommodate the unique demands of the battery industry, such as rapid innovation cycles and stringent regulatory requirements. Studies highlight that general-purpose ERP systems may not effectively integrate with the specific processes required in niche industries like battery manufacturing, where the high costs of customization and the challenges of meeting industry-specific needs can present significant barriers (Pattanayak et al., 2019). The combination of high costs and limitations in addressing industry-specific needs underscores the necessity for a cost-effective, custom-designed automated system.

Recent studies have also highlighted the importance of integrating real-time data-sharing capabilities to improve team collaboration, which is critical in enhancing decision-making and operational efficiency. Integration within supply chains can significantly improve operational performance by reducing risks and streamlining processes (Munir et al., 2020). As Fraunhofer continues to expand, adopting such technologies is not only a strategic imperative but also a necessity to meet operational and environmental objectives.

**Objectives:**

1. Centralize Data Aggregation for Supplier Management: Establish a unified platform for the collection and analysis of supplier data to streamline management processes and enhance supplier relationships.

2. Integrate Supply Chain Processes: Develop a system that integrates the supply chain to better manage risks, address uncertainties, and handle the complexities in the battery production industry.

3. Enable Real-Time Monitoring and Recommendations: Implement a system capable of real-time data analysis and the generation of actionable recommendations to improve decision-making and operational efficiency.

4. Support Sustainable Practices: Design the system to align with Fraunhofer’s commitment to sustainability, ensuring that procurement processes contribute positively to environmental objectives.

**References:**
* Vieira, A. A. C., Dias, L., Santos, M. Y., Pereira, G., & Oliveira, J. A. (2020). Supply chain data integration: A literature review. Journal of Industrial Information Integration, 19, 100161. DOI:10.1016/j.jii.2020.100161

* Pattanayak, S., Roy, S., & Satpathy, B. (2019). Does Integration of Business Processes and ERP Improves Supply Chain Performances? Evidence from Indian Capital Goods Industry. Vision: The Journal of Business Perspective, 23(3), 341-356. DOI:10.1177/0972262919862902

* Munir, M., Jajja, M. S. S., Chatha, K. A., & Farooq, S. (2020). Supply chain risk management and operational performance: The enabling role of supply chain integration. International Journal of Production Economics, 227, 107667. DOI:10.1016/j.ijpe.2020.107667
 
# Goal Formulation

After analyzing the problem statement and thoroughly understanding the operational needs of the organization, we decided to develop an intelligent tool for supplier selection and order optimization. Our tool consist of the following modules:

1. Supplier Management: This module aims to improve the supplier selection process and strategic sourcing by centralizing data and providing an interactive user interface. It will help maintain up-to-date and accurate information like location, type of material, lead time, carbon dioxide emissions, distance, and price related to individual suppliers. Comprehensive material data & map functionality facilitate real-time insights and prompt responses​ for searches about material suppliers. One can utilize mapping functionality to locate material suppliers based on their geographic locations and access price-related information for the materials they provide. The supplier reliability index provided in this module helps evaluate supplier trustworthiness​.

2. Production Management: Ensure that the material needs for ongoing projects are aligned with the availability of suppliers to ensure the right quantity and quality of materials are available at the right time. This module provides clear visibility of open projects, products under manufacture, and the amount and type of materials required in the manufacturing process. The project-level data realized in this module helps organizations monitor their material availability based on their project needs. This module aims to enhance the efficiency of battery manufacturing projects. The production overview dashboard offers insights into planned production volumes per kilowatt for a calendar week. Additionally, it provides real-time stock availability, allowing for clear visibility of material requirements for ongoing projects.

3. Order Recommendation: This module streamlines procurement scheduling by accounting for varying material demands. The order management module offers clear visibility of the quantity required, price, and average lead time of individual materials to enhance order planning.The order planning dashboard includes geopolitical, sustainability, and reliability risk indices of key material suppliers, which helps select suitable suppliers to place important orders, making the supply chain more resilient and sustainable.

Our tool has enabled centralized data aggregation for efficient supplier management. Additionally, it enhances visibility into current projects and production status, providing a clearer understanding of material requirements. Moreover, the exhaustive information provided by our tool on different cell types, material demands, and the sustainability and risk indices of various suppliers will assist Fraunhofer in optimizing their procurement schedule. The digital tool is easily adaptable to Fraunhofer's infrastructure and will facilitate a transition away from their manual approach, ultimately making their supply chain more resilient.

