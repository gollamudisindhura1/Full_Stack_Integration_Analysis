# Full-Stack Integration Analysis - LAB 1

1. CORS Explained: In your own words, explain what a CORS error is and why it occurs in a typical MERN stack application with separate client and server repositories. Describe two different strategies a developer could use to resolve CORS issues during local development.
- A CORS error happens when the frontend and backend are running on different URLs or ports and the browser blocks the request. In a Full Stack app, React usually runs on one port and Express runs on another port. Because they are different, the browser thinks the request might not be safe.

- CORS exists to protect users. It stops websites from secretly sending requests to another server without permission. Even if the backend works correctly, the browser will block the response if the server does not allow that origin.

- One way to fix CORS during development is by enabling CORS on the backend using middleware like cors in Express. This tells the server which origins are allowed. Another way is to use a proxy in the React app. With a proxy, React sends requests through its own server, so the browser thinks everything comes from the same place. Both methods are common in development.

2. Environment Management: Why is it considered a bad practice to hardcode API URLs directly into client-side React code? Explain how environment variables (.env files) help solve this on both the client (REACT_APP_...) and server (dotenv package).
-  Hardcoding API URLs in React code is a bad practice because it makes the app hard to change and unsafe. If the backend URL changes, we must update the code everywhere. It can also expose sensitive information if the code is shared publicly.

- Environment variables help solve this problem. In React, variables that start with REACT_APP_ store values like API URLs safely. On the backend, the dotenv package loads values from a .env file. This way, we can change settings without changing the code, and we can keep secrets out of GitHub.

3. Data Fetching Trade-offs: The lessons covered both the native fetch API and the axios library for making API requests. Based on the resources and your own understanding, describe one key advantage of using axios over fetch for a complex application.
- Axios is easier to use than the native fetch API for bigger applications. Axios automatically converts responses to JSON and handles errors better. It also allows features like interceptors, which help with authentication and error handling. Because of this, Axios reduces extra code and makes the app easier to manage.