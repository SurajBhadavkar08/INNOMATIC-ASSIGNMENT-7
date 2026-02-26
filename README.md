# Assignment 6: Class-Based Logic Building Tasks

This repository contains Python solutions for six real-world problems implemented using Object-Oriented Programming (OOP) concepts. Each problem uses Python classes to define structural attributes and methods that emulate real-world behavior. All solutions are bundled in the `Assignment6_Classes.ipynb` Jupyter Notebook.

## Code Explanations

### Problem 1: Smart Light Controller
**Class Name**: `SmartLight`
**Description**: Simulates a smart home automation system where a smart light can be toggled on or off.
- **Attributes**:
  - `name` (string): Stores the name of the smart light (e.g., "Bedroom Light").
  - `status` (string): Stores the current status of the light. Defaults to `"OFF"` when instantiated.
- **Methods**:
  - `turn_on()`: Updates `status` to `"ON"`.
  - `turn_off()`: Updates `status` to `"OFF"`.
  - `display_status()`: Prints the current status of the light using an f-string (e.g., "Bedroom Light is ON").

### Problem 2: Employee ID Card System
**Class Name**: `EmployeeIDCard`
**Description**: Represents a corporate HR system for storing and displaying employee identity details.
- **Attributes**:
  - `name` (string): Stores the employee's name.
  - `emp_id` (string): Stores the employee's unique identifier.
  - `department` (string): Stores the department where the employee works.
- **Methods**:
  - `display_details()`: Prints a cleanly formatted block representing an ID card containing the employee's Name, ID, and Department.

### Problem 3: Mobile Contact Record
**Class Name**: `Contact`
**Description**: Mimics a mobile phone's contact application to save and display contact names and their phone numbers.
- **Attributes**:
  - `name` (string): Stores the name of the contact.
  - `phone` (string/integer): Stores the phone number of the contact.
- **Methods**:
  - `display_contact()`: Prints out the saved contact details, providing a formatted display showing the Name and Phone.

### Problem 4: Product Price Tag Generator
**Class Name**: `ProductPriceTag`
**Description**: Designed for retail billing systems to output a formatted price tag for a given product.
- **Attributes**:
  - `name` (string): Stores the name of the product.
  - `price` (number): Stores the price of the product.
- **Methods**:
  - `display_tag()`: Prints a standardized price tag, displaying the product name and formatting the price with a Rupee symbol (`₹`).

### Problem 5: Movie Rating Display System
**Class Name**: `MovieRating`
**Description**: Designed for streaming platforms to store a movie name and rating, and display it in a user-friendly way.
- **Attributes**:
  - `name` (string): Stores the movie title.
  - `rating` (float): Stores the aggregated rating score.
- **Methods**:
  - `display_details()`: Outputs the movie name and dynamically parses the rating score to visually represent it out of 5 (e.g., `4.8 / 5`).

### Problem 6: Delivery Address Manager
**Class Name**: `DeliveryAddress`
**Description**: Used in courier and logistics platforms to manage and display customer deliveries.
- **Attributes**:
  - `customer_name` (string): The recipient's name.
  - `address` (string): The desired delivery location.
- **Methods**:
  - `display_details()`: Prints a neat block for delivery logs outlining both the customer name and target address.

## How to Run
The `Assignment6_Classes.ipynb` file can be opened directly in any Jupyter environment (such as Jupyter Notebook, JupyterLab, or VS Code with Jupyter extensions installed). Simply run the code cells sequentially to view the results for each class instantiation.
