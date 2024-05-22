# Name and logo
![image](https://github.com/Juanz231/TechnoStyleFashion/assets/104535792/5ff3f282-d3a8-44c9-9244-16b1617ce6dc)
# Verbal model.
Our web service specializes in analyzing and searching for clothing items or accessories through photos or images. The primary functionalities include:
* The customer will have the option to reserve and/or purchase it on our website for delivery, or buy it at the physical store. Our platform provides a seamless experience, allowing users to explore, reserve, and purchase products online, or visit our brick-and-mortar store for an in-person shopping experience.
* Customers will have their own account to add items to a wishlist, especially when the garment is on sale. This personalized feature allows users to curate their desired items and be notified of discounts, enhancing their shopping experience on our platform.
* Customers will be able to upload photos from anywhere and search for them in our database. This convenient feature empowers users to find similar items or products they desire by simply uploading images, offering them a seamless and efficient shopping experience.
* There will be a main page where users can also view trending or most searched-for clothing items. This central hub provides users with insights into the latest fashion trends and popular products, enhancing their browsing experience and helping them stay informed.
* We will have a chat where you can ask questions or suggest topics for the website. This interactive feature allows for real-time communication with our team, fostering engagement and providing users with personalized assistance and support.
* Users will be able to leave comments on the clothing items on the page and give them a rating for others to read. This feature promotes user engagement and fosters a sense of community by allowing users to share their opinions and experiences with others, helping fellow shoppers make informed decisions.
> We will have administrative users who will monitor the photos uploaded or displayed, as well as address any complaints or important notices that require action for the improvement of user experience. This ensures that our platform maintains high standards of quality and responsiveness, providing users with a safe and enjoyable shopping environment.
# Class Diagram
![image](https://github.com/Juanz231/TechnoStyleFashion/assets/104535792/9289e4c7-efea-4fcb-ac17-08dffd5398f8)
## Class Diagram Description
### User
We will have a User class that will have attributes such as Name, Phone Number, Email Address, and Address. The class will have the following class methods and Attributes:
* **Attributes:** 
1. Name (String) 
2. Phone Number (Int) 
3. Email Address (String) 
4. Address (String)
* **Methods:**
1. Login(): Used for loggind into our platform.
2. GoToMenu(): Navigates back to or displays a menu.
3. Signin(): Registers a new user on our platform.
### Search
Manages product searches within the system. Stores search queries and a menu list. Provides methods for menu navigation, shop access, and product retrieval.
* **Attributes:** 
1. Productsearch(String)
2. Menu(List)
* **Methods:**
1. GoToMenu(): Navigates back to or displays a menu.
2. GoToShop(): Navigates to the shop section.
3. GetProduct(): Retrieves product information based on the search query.
### Shops
Represents a store in the system. Stores store name, phone number, and address. Provides methods for product availability verification and product information retrieval.
* **Attributes:**
1. NameShop (String)
2. PhoneNumber (Int)
3. Address (String)
* **Methods:**
1. ProductVerification(): Verifies the availability of a product in the shop
2. Product(): Retrieves information about the product from the shop
### Shopping Cart
Manages the user's shopping cart. Stores a list of selected shops, products, postal code, and delivery address. Provides methods for payment processing, shop addition, purchase delay, address change, and sale scheduling.
* **Attributes:**
1. ShopSelect (List)
2. Bill (String)
3. Product (List)
4. PostalCode (String)
5. Address (String)
* **Methods:**
1. Pay(): Processes payment for the items in the shopping cart.
2. AddShop(): Adds a shop to the selected shops list.
3. DelayShop(): Delays the purchase from a shop in the selected shops list.
4. ChangeAddress(): Changes the delivery address for the shopping cart.
5. ScheduleSale(): Schedules a sale for the items in the shopping cart.
### Simulations
Manages simulations within the system. Stores a 3D avatar and a product list. Provides methods for adding products, setting the avatar, and generating simulation bills.
* **Attributes:**
1. Avatar (3D)
2. Product (List)
* **Methods:**
1. AddProduct(): Adds a product to the simulation.
2. SetAvatar(): Sets the 3D avatar for the simulation.
3. BillSimulations(): Generates a bill for the simulation, including the cost of the products.
### Pays
Manages payment methods within the system. Stores PayPal and credit card information. Provides methods for payment verification and adding credit cards.
* **Attributes:**
1. PayPal (String)
2. CreditCard (Int)
* **Methods:**
1. PayVerification(): Verify the payment details provided.
2. AddCard(): Add a new credit card to the payment methods.
### Delivery
Manages product deliveries. Stores user address and name. Provides methods for transportation and pickup.
* **Attributes:**
1. AddressUser (String)
2. NameUser (String)
* **Methods:**
1. Transport(): Initiates the transportation process for the delivery.
2. PickItUp(): Allows the user to pick up the delivery.
# Previous Arquitecture Diagram
![diagrama-arquitectura1 drawio](https://github.com/Juanz231/TechnoStyleFashion/assets/104535792/b5441a19-9e2e-4ecd-8cf0-ed481fe1fa4f)
# New Arquitecture Diagram
![diagrama-nuevo-2 drawio](https://github.com/Juanz231/TechnoStyleFashion/assets/104535792/fedda48d-7483-436e-926c-68d91dfb7fef)
(Open in a New Tab, the Diagram is big)
![diagrama-arquitectura](https://github.com/Juanz231/TechnoStyleFashion/assets/104535792/7b040036-ccb6-4cfe-b91f-ebe65ad963f4)

## Links
* **[Back to Principal Page](https://github.com/Juanz231/TechnoStyleFashion/wiki)**

