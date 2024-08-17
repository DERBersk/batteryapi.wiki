# Motivation

The rapid transition to electric vehicles (EVs) and the corresponding rise in battery demand underscore the critical need for advanced supply chain management in the battery industry. With EV sales projected to increase from 10.5 million in 2022 to 27 million by 2026, representing an annual growth rate of over 26%, and 75% of cars expected to be electric by 2040, the demand for lithium-ion batteries (LIBs) is set to skyrocket. This growth is fueled by significant investments in battery technology, estimated at $23.5 billion annually between 2023 and 2030, highlighting the strategic importance of efficient battery production processes.

However, the complexity of battery production presents substantial challenges, particularly in supply chain coordination and integration. The industry must address these challenges while also advancing environmental and social objectives, such as reducing carbon emissions and ensuring sustainable resource use. Current research in supplier selection often neglects these critical factors, leading to inefficiencies and gaps in meeting sustainability targets.

Fraunhofer, a leading research organization, is at the forefront of expanding its battery production capabilities to meet this growing demand. However, the organization’s current reliance on manual processes, particularly the extensive use of Excel for procurement planning, has resulted in significant inefficiencies and risks. These manual methods are not only time-consuming but also prone to errors, and they lack the ability to handle the complex, dynamic nature of modern supply chains.

Given the anticipated increase in production scale, Fraunhofer requires a more sophisticated approach to supplier selection and order management. The need for centralized data aggregation and smart decision-making tools is paramount to improving efficiency, reducing costs, and meeting both environmental and operational goals. This project aims to address these needs by developing an intelligent tool for supplier management and order recommendation that integrates real-time data, supports sustainability objectives, and is adaptable to Fraunhofer’s expanding infrastructure.

References:
* Boostani, A., Jolai, F., & Bozorgi-Amiri, A. (2021). Designing a sustainable humanitarian relief logistics model in pre-and postdisaster management.International journal of sustainable transportation, 15(8), 604-620.
* BloombergNEF. (2023). BNEF Electric Vehicle Outlook 2023. Bloomberg Finance L.P.
* Saputro, T. E., Figueira, G., & Almada-Lobo, B. (2022). A comprehensive framework and literature review of supplier selection under different purchasing strategies. Computers & Industrial Engineering, 167, 108010. https://doi.org/10.1016/j.cie.2022.108010
* Hu, S., Dong, Z. S., & Lev, B. (2022). Supplier selection in disaster operations management: Review and research gap identification. Socio-Economic Planning Sciences, 82, 101302. https://doi.org/10.1016/j.seps.2022.101302
* Berger, K., Baumgartner, R. J., Weinzerl, M., Bachler, J., Preston, K., & Schöggl, J.-P. (2023). Data requirements and availabilities for a digital battery passport – A value chain actor perspective. Cleaner Production Letters, 4, 100032. https://doi.org/10.1016/j.clpl.2023.100032


# Problem Formulation
Fraunhofer's battery procurement processes are currently burdened by outdated manual methods, primarily relying on Excel spreadsheets. These methods are not only time-consuming but also likely to lead to significant inefficiencies and errors, which spread across the organization, causing delays and inconsistencies in critical operations. This reliance on manual processes has created obstacles that make it difficult to respond swiftly and effectively in a rapidly evolving market (Tang et al., 2023)

As Fraunhofer expands its battery production capabilities, the limitations of these outdated systems have become increasingly obvious. The lack of real-time data sharing and collaboration tools across multiple Fraunhofer offices adds to the problem, making it difficult to synchronize efforts and make informed decisions. The current setup forces procurement teams to rely heavily on gut instincts rather than data-driven insights, increasing the risk of costly mistakes and missed opportunities (Li et al., 2020).

While some Fraunhofer offices have adopted alternative ERP tools to address these challenges, these solutions come with their own set of problems. High costs and a lack of customization to meet the specific needs of the battery industry have made these tools a less-than-ideal fit. The necessity for a more tailored, cost-effective solution is clear—a system that not only meets the specific demands of battery production but also integrates seamlessly with Fraunhofer's broader objectives (Ziemba & Gago, 2022).

To address these challenges, this project sets the following objectives: 

* Centralize data aggregation for supplier management. 

* Enable integration of supply chain processes to manage risks, uncertainties, and complexities. 

* Provide real-time monitoring and a system of recommendations to enhance decision-making and operational efficiency. 

* Support sustainable practices and meet environmental objectives. 

References:

* Li, Z., Guo, H., Barenji, A. V., Wang, W., Guan, Y., & Huang, G. (2020). A sustainable production capability evaluation mechanism based on blockchain, LSTM, analytic hierarchy process for supply chain network. International Journal of Production Research, 58(22), 7399-7419. https://doi.org/10.1080/00207543.2020.1740342

* Ziemba, P., & Gago, I. (2022). Uncertainty of preferences in the assessment of supply chain management systems using the PROMETHEE method. Symmetry, 14(5), 1043. https://doi.org/10.3390/sym14051043


 
# Goal Formulation

After analyzing the problem statement and thoroughly understanding the operational needs of the organization, we decided to develop an intelligent tool for supplier selection and order optimization. Our tool consist of the following modules:

1. Supplier Management: This module aims to improve the supplier selection process and strategic sourcing by centralizing data and providing an interactive user interface. It will help maintain up-to-date and accurate information like location, type of material, lead time, carbon dioxide emissions, distance, and price related to individual suppliers. Comprehensive material data & map functionality facilitate real-time insights and prompt responses​ for searches about material suppliers. One can utilize mapping functionality to locate material suppliers based on their geographic locations and access price-related information for the materials they provide. The supplier reliability index provided in this module helps evaluate supplier trustworthiness​.

2. Production Management: Ensure that the material needs for ongoing projects are aligned with the availability of suppliers to ensure the right quantity and quality of materials are available at the right time. This module provides clear visibility of open projects, products under manufacture, and the amount and type of materials required in the manufacturing process. The project-level data realized in this module helps organizations monitor their material availability based on their project needs. This module aims to enhance the efficiency of battery manufacturing projects. The production overview dashboard offers insights into planned production volumes per kilowatt for a calendar week. Additionally, it provides real-time stock availability, allowing for clear visibility of material requirements for ongoing projects.

3. Order Recommendation: This module streamlines procurement scheduling by accounting for varying material demands. The order management module offers clear visibility of the quantity required, price, and average lead time of individual materials to enhance order planning.The order planning dashboard includes geopolitical, sustainability, and reliability risk indices of key material suppliers, which helps select suitable suppliers to place important orders, making the supply chain more resilient and sustainable.

Our tool has enabled centralized data aggregation for efficient supplier management. Additionally, it enhances visibility into current projects and production status, providing a clearer understanding of material requirements. Moreover, the exhaustive information provided by our tool on different cell types, material demands, and the sustainability and risk indices of various suppliers will assist Fraunhofer in optimizing their procurement schedule. The digital tool is easily adaptable to Fraunhofer's infrastructure and will facilitate a transition away from their manual approach, ultimately making their supply chain more resilient.

