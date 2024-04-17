# Tech:

Frontend: HTML, CSS, and JavaScript
   - Bootstrap for styling (easy to use CSS framework)

Backend: Node.js with Express

Database: MongoDB

Server: Can use Node.js to run locally

# Basic Features:

Frontend:
   - basic web pages using HTML/CSS.
   - Use forms to get user input and AJAX with fetch API/axios to send data to backend without needing a page refresh

Backend:
   - Set up basic Express server that listens to routes for incoming requests (POST request when a user submits a product search for example)
   - Implement endpoints that interact with third-party APIs to fetch product data

Database (MongoDB):
   - Implement database that allows user to keep a “cart” with list of links and prices


## Handling Price Data:

Couple ways we could do this:

1. Web Scraping:
   - Could implement some way to parse HTML for price data, probably wouldn’t be hard. Alternatively:

2. APIs:
   - A lot of retailers offer APIs, but you normally have to register and sometimes pay to use them.

Because these are our options, I say we stick with 3-6 retailers to compare prices with, at least to start.

# User Experience:

When users visit the landing page, they see a 'Welcome' message and an 'Enter SKU' input field. Upon entering a SKU and pressing enter, the page updates, without refreshing, to display a sorted list of prices for that item from different retailers, starting with the lowest price. Each price entry includes a link to purchase the item and a button to add to cart. Above the list, a 'Do Another Search' button appears, allowing users to reset the input field and search for another item.

# Explanation:

1. Initial page load

- Landing page is loaded into the browser. This page uses HTML for the basic layout, CSS (bootstrap?) for styling, and JavaScript for dynamic behavior.


2. User Inputs SKU and submits

- When user enters a SKU and hits submit, the event listener attached to the button catches this

- A function sends an AJAX request to the server with the SKU as a parameter. We could do this with the fetch API.


3. Server side processing

- The server receives the AJAX request at the specified route. It could then call some function that uses API requests to retailers or web scrapes data, whichever we want to do. It could then sort the data by price or something idk


4. Client Receives Data

- Some client side JavaScript function could receive the list of prices and update the UI
-Next to each product entry is a button to add to cart, which will just be a list of links with associated prices. Can use an event listener tied to a function that adds entry to database.


5. Reset/Search Again

- Above the displayed prices, a "Do Another Search" button is also added. This button can clear the results and allow a new input