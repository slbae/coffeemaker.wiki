## Login 
***
- When a user starts the application, they see the default login screen.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326login_empty.png)

##### Login as Customer
- As a customer, they will be prompted to enter their username and password. Assuming their user role, username, and password are correct, they will be redirected to the customer's main page. This page also has a logout button that will take you back to the login page.
##### Login as Staff
- As a staff member, they will be prompted to enter their username and password. Assuming their user role, username, and password are correct, they will be redirected to the staff's main page. This page also has a logout button that will take you back to the login page.

## Customer Main Page
***
- After logging in and being authenticated as a valid customer, the customer will see their options on the customer main page. The customer has the option to order a beverage or pickup an order.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326customerMainPage.png)

### Order Beverage

- After selecting to order a beverage, the customer will be redirected to the Order Beverage Page.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326orderBeverageEmpty.png)

- Then customer can select from the given recipes in the system and add a recipe to order. 

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326orderBeverage_recipeSelect.png)

- They can then enter the amount to pay and place their order if they have paid enough. 

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326orderBeverage_payment.png)

- Once the order has been placed successfully, the change will be displayed.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326change.png)

### Pickup Order

- After selecting to pickup an order, the customer will be redirected to the Pickup Order Page.

- If the customer has not placed an order or the order has not been fulfilled by a staff member the pickup order page will be empty.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326pickup_noOrder.png)

- Once the customer has placed the order and it has been fulfilled the pickup order page will be updated with the order to pickup.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326pickupWithOrder.png)

## Staff Main Page
***
- After logging in and being authenticated as a valid staff member, the staff member will see their options on the staff main page. The staff member has the option to view and fulfill beverage orders, add inventory, add a recipe, edit a recipe, delete a recipe, and add an ingredient. All of these options except for view and fulfill orders are pre-existing functionality and should already be understood by any user.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326staffMainPage.png)

### View and Fulfill Order
- After selecting to view and fulfill order, the staff member will be redirected to this page. The staff member can view the current orders that need to be made and select a single order at a time to fulfill if there is enough ingredients in the inventory.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326fulfillWithOrder.png)

- Upon fulfilling the order, the order will be removed from the list of current orders and will notify the staff when an order has been successfully fulfilled.

![](https://github.com/slbae/coffeemaker/blob/main/CoffeeMaker-TeamProject/images/326fulfill_success.png)