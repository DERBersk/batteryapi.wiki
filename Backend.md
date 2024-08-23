# Battery API Documentation

Currently launched on the vercel environment under the following link: https://batteryapi-phi.vercel.app/.

## Data Structure

![Data Structure Image](lib/images/UML.drawio.png)

* Suppliers provide various Materials. Each material has specific Prices that can vary over time and have different lead_times based on the supplier.
* Materials are used in Products, and the amount of material required is recorded in the Material_per_Product relationship.
* Projects involve the production of certain Products over specified time periods.
* Weekly_Material_Demand and Base_Production_Volume manage the weekly demand and the user defined production volumes for each week, respectively.
* Users and Options tables are used for managing user information and strategy options.

## Endpoints

The Battery API offers a range of endpoints to facilitate interactions with user data, supplier information, pricing details, product management, project tracking, and test data generation. Each endpoint serves a specific purpose within the system, allowing integration and manipulation of data to meet diverse requirements. Below is a comprehensive list of endpoints categorized based on their respective functionalities. 

### KPI related

Under this endpoint, all KPIs can be accessed and / or generated. The KPIs are Country-Risk, ... 

* [Show Country-Risk](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/countryrisk.md) `GET /api/kpi/countryrisk`
* [Show and Calculate Weekly Material Demand](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/weeklyDemand.md) `GET /api/kpi/materialDemand`
* [Show and Calculate Optimal Orders](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/optimalOrder.md) `GET /api/kpi/optimalOrders` & `GET /api/kpi/optimalOrdersOneWeek`
* [Calculate Supplier Reliability](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/reliability.md) `GET /api/kpi/reliability`
* [Calculate Supplier Risk](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/riskindex.md) `GET /api/kpi/riskindex`
* [Calculate Supplier Sustainability](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/sustainabilityindex.md) `GET /api/kpi/susindex`
* [Show Critical Suppliers](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/criticalSuppliers.md) `GET /api/kpi/criticalSuppliers`
* [Show all incoming Orders](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/incomingOrders.md) `GET /api/kpi/incomingOrders`
* [Show all Materials without Supplier](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/materialWithoutSupplier.md) `GET /api/kpi/materialWithoutSupplier`
* [Show Material Per Supplier Entries Without Price](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/materialPerSupplierWithoutPrice.md) `GET /api/kpi/MaterialPerSupplierWithoutPrice`
* [Show Products without BOM](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/productsWithoutMaterials.md) `GET /api/kpi/productsWithoutMaterials`
* [Show the most produced Product](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/mostProduced.md) `GET /api/kpi/mostProduced`
* [Show the Order Volume in the past year](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/orderVolume.md) `GET /api/kpi/orderVolume`
* [Show and Calculate Weekly Production](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/production.md) `GET /api/kpi/production`
* [Show Material Demand over the next 5 weeks](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/materialDemand5Weeks.md) `GET /api/kpi/materialDemand5Weeks`
* [Show Product Demand over the next 5 weeks](https://github.com/DERBersk/batteryapi/blob/main/documentation/kpi/productDemand5Weeks.md) `GET /api/kpi/productDemand5Weeks`

### Material related

The Material endpoint provides functionality for managing material data within the Battery API. Materials can be retrieved, created, and deleted using respective HTTP methods.

* [Show Material](https://github.com/DERBersk/batteryapi/blob/main/documentation/material/get.md) : `GET /api/materials/`
* [Create Material](https://github.com/DERBersk/batteryapi/blob/main/documentation/material/post.md) : `POST /api/materials/`
* [Delete Material](https://github.com/DERBersk/batteryapi/blob/main/documentation/material/delete.md) : `DELETE /api/materials/`


### User related

The User endpoint provides functionality for managing user data within the Battery API. Users can be retrieved, created, and deleted using respective HTTP methods.

* [Show User](https://github.com/DERBersk/batteryapi/blob/main/documentation/user/get.md) : `GET /api/user/`
* [Create User](https://github.com/DERBersk/batteryapi/blob/main/documentation/user/post.md) : `POST /api/user/`
* [Delete User](https://github.com/DERBersk/batteryapi/blob/main/documentation/user/delete.md) : `DELETE /api/user/`

### Supplier related

The Supplier endpoint enables the management of supplier information within the Battery API. Suppliers can be retrieved, created, and deleted using respective HTTP methods.

* [Show Supplier](https://github.com/DERBersk/batteryapi/blob/main/documentation/supplier/get.md) : `GET /api/supplier/`
* [Create Supplier](https://github.com/DERBersk/batteryapi/blob/main/documentation/supplier/post.md) : `POST /api/supplier/`
* [Delete Supplier](https://github.com/DERBersk/batteryapi/blob/main/documentation/supplier/delete.md) : `DELETE /api/supplier/`

### Price related

The Price endpoint offers functionality for managing pricing details within the Battery API. Prices can be retrieved, created, and deleted using respective HTTP methods.

* [Show Price](https://github.com/DERBersk/batteryapi/blob/main/documentation/price/get.md) : `GET /api/price/`
* [Create Price](https://github.com/DERBersk/batteryapi/blob/main/documentation/price/post.md) : `POST /api/price/`
* [Delete Price](https://github.com/DERBersk/batteryapi/blob/main/documentation/price/delete.md) : `DELETE /api/price/`

### Product related

The Product endpoint provides capabilities for managing product data within the Battery API. Products can be retrieved, created, and deleted using respective HTTP methods.

* [Show Product](https://github.com/DERBersk/batteryapi/blob/main/documentation/product/get.md) : `GET /api/product/`
* [Create Product](https://github.com/DERBersk/batteryapi/blob/main/documentation/product/post.md) : `POST /api/product/`
* [Delete Product](https://github.com/DERBersk/batteryapi/blob/main/documentation/product/delete.md) : `DELETE /api/product/`

### Project related

The Project endpoint facilitates the management of project information within the Battery API. Projects can be retrieved, created, and deleted using respective HTTP methods.

* [Show Project](https://github.com/DERBersk/batteryapi/blob/main/documentation/project/get.md) : `GET /api/project/`
* [Create Project](https://github.com/DERBersk/batteryapi/blob/main/documentation/project/post.md) : `POST /api/project/`
* [Delete Project](https://github.com/DERBersk/batteryapi/blob/main/documentation/project/delete.md) : `DELETE /api/project/`

### External Production Data related

The External Production Data endpoint allows for management of additional production plans to the projects. External Production Data can be retrieved and updated using respective HTTP methods.

* [Show External Production Data](https://github.com/DERBersk/batteryapi/blob/main/documentation/external_production/get.md) : `GET /api/externalproduction/`
* [Create External Production Data](https://github.com/DERBersk/batteryapi/blob/main/documentation/external_production/post.md) : `POST /api/externalproduction/`

### Order related

The Order endpoint allows for management of Historical and current Orders. Order Data can be retrieved, created and deleted using respective HTTP methods.

* [Show Orders](https://github.com/DERBersk/batteryapi/blob/main/documentation/order/get.md) : `GET /api/order/`
* [Create Orders](https://github.com/DERBersk/batteryapi/blob/main/documentation/order/post.md) : `POST /api/order/`
* [Delete Order](https://github.com/DERBersk/batteryapi/blob/main/documentation/order/delete.md) : `DELETE /api/order/`

### External Communication related

The Communication endpoints allow for emails to be sent out to suppliers including a link to the `update-form.html`, which then allows the supplier to enter necessary data themselves.

* [Send Email Link](https://github.com/DERBersk/batteryapi/blob/main/documentation/external/generate_link.md) : `POST /api/external/generate_link/`
* [Update Supplier Data Form](https://github.com/DERBersk/batteryapi/blob/main/documentation/external/update_data.md) : `POST,GET /api/external/generate_link/`

### Options related

The Options endpoint allows for management of the general Options. Order Data can be retrieved, created and edited using respective HTTP methods.

* [Show Options](https://github.com/DERBersk/batteryapi/blob/main/documentation/options/get.md) : `GET /api/options/` | `GET /api/options/weights`
* [Create/Edit Options](https://github.com/DERBersk/batteryapi/blob/main/documentation/options/post.md) : `POST /api/options/`| `POST /api/options/weights`

## Development Environment Setup

### Regular setup

1. Pull the Repository from GitHub ([Repository Link](https://github.com/DERBersk/batteryapi))
2. Install python ([Python Installation](https://www.python.org/downloads/))
3. Install all packages from the [requirements.txt](requirements.txt) file
4. Configure the [config.json](config.json) document by entering:
    * the Email information
    * the Company Name
    * the database (when developing, a path to a data.db file suffices)
5. Run `python api/app.py` in the terminal (also possible in VSCode or other editors)

When completing the steps, the BatteryAPI is running. An other way to launch the application is to use Docker, which is described in the following.

### Installation with Docker

1. Pull the Repository from GitHub ([Repository Link](https://github.com/DERBersk/batteryapi))
2. Install docker ([Docker Installation](https://docs.docker.com/get-docker/))
3. Configure the [config.json](config.json) document by entering:
    * the Email information
    * the Company Name
    * the database (when developing, a path to a data.db file suffices)
4. Run `docker build --tag batteryapi .` to build an image
5. Run `docker run -d -p 5000:5000 batteryapi` to start the image

After these four steps, the Container is built and deployed.

### Development Information

Local development is the fastest way to implement new features and to test them. Generally it is advised to work with a regular setup, as with docker, after every change, the image has to be stopped, rebuild and started, while with the regular installation, the testing can start in a matter of seconds.

## File Structure

The code is currently structured the following way:

```
├── api
│   ├── app.py
├── documentation
│   ├── ...
├── functions
│   ├── ...
├── lib
│   ├── ...
├── models
│   ├── ...
├── routes
│   ├── ...
├── templates
│   ├── ...
└── extensions.py
```

* `api/app.py` is the core of the project and activates all routes and initiates the database. This file is called when starting the application.
* `documentation` encompasses all Markdown files regarding routing and a guide on how to add new fields.
* `functions` includes all Python files regarding more complex functions to be separated from the route files.
* `lib` holds all files that are in the category of either data or images.
* `models` includes all database structures (tables and columns) and their respective functions to be used on one specific instance of the table.
* `routes` regards all defined routes. These do not have to be but currently are all registered in the app.py file.
* `templates` includes all html files used for supplier access.
* `extensions.py` defines all Singleton objects, such as the database and the scheduler