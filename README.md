# Travlr Getaways

## Architecture

The frontend of this project used two different approaches. The customer-facing side was built with Express HTML using Handlebars templates, which works as a traditional multi-page application where each page request goes to the server and a full HTML page gets rendered and sent back. The admin side was built as a single-page application (SPA) using Angular. The SPA approach loads once and then dynamically updates the page content without full page reloads, which makes it feel a lot faster and more responsive for the admin users who are constantly adding, editing, and deleting trips. JavaScript ties both sides together since it runs the Express server on the backend and powers the Angular frontend.

The backend uses a NoSQL MongoDB database because the data structure for this application works really well with a document-based model. Trip data doesn't have a ton of complex relationships between tables like you'd see in a relational database. MongoDB stores data as JSON-like documents, which makes it a natural fit when you're already working with JSON on both the frontend and backend. It also scales well and is flexible when the data structure needs to change, since you don't have to deal with rigid schemas and migrations like you would with SQL.

## Functionality

JSON and JavaScript are related but serve different purposes. JavaScript is a programming language used to build the application logic, while JSON is a lightweight data format used for storing and transferring data. JSON is what ties the frontend and backend together in this project. When the Angular SPA makes an HTTP request to the Express API, the data gets sent and received as JSON. MongoDB also stores data in a JSON-like format (BSON), so the data flows naturally from the database through the API to the frontend without needing a bunch of conversions.

One major instance of refactoring was converting the static HTML trip pages on the customer side into dynamic Handlebars templates that pull trip data from the database instead of having it hardcoded. Another was building reusable Angular components on the admin side. For example, the trip-card component gets reused for every trip in the listing rather than duplicating HTML for each one. The benefits of reusable UI components include less duplicated code, easier maintenance since you only have to update one component instead of many, and a more consistent look and feel across the application.

## Testing

In a full stack application, API testing involves verifying that the different HTTP methods (GET, POST, PUT, DELETE) work correctly at each endpoint. For this project, GET requests to /api/trips retrieve trip data and are publicly accessible, while POST, PUT, and DELETE requests require a valid JWT token for authorization. Testing these secured endpoints adds complexity because you have to first authenticate, get a token, and then include that token in the Authorization header of your request. Without a valid token, the API returns a 401 Unauthorized response. Tools like Postman are useful for testing these endpoints manually by letting you set headers and inspect responses to make sure everything is working as expected.

## Reflection

This course has been really valuable in helping me understand how a full stack application comes together from start to finish. Before this class, I had worked with individual pieces like frontend frameworks and backend APIs, but building a complete MEAN stack application gave me a much better understanding of how all those pieces connect. I developed skills in Express.js routing and middleware, Angular component architecture, MongoDB data modeling, and implementing JWT-based authentication. These are all skills that employers are actively looking for, and having a working full stack project in my portfolio gives me something concrete to show in interviews. The experience of building both the customer-facing and admin sides of the same application also taught me how to think about different user needs and design accordingly, which is a perspective that will make me a stronger developer going forward.
