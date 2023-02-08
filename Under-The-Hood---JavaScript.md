## Describing what's happening under the hood in JavaScript/node.js
>This section will help with understanding what is happening behind the scenes in your project to make things work. It will handle questions like:
>* How do you start a project in node.js?
>* How does this language get interpreted?
>* What data is passed between functions?
>* Client/Server Configuration

---

## Creating your node.js app
> In order to get started in JavaScript, you'll need to embed the script into a web-host, either through your own HTML cite, or NodeJS. For our purposes we'll be running things on NodeJS.
```JavaScript
/* Code Sample from the Below Reference! */
const http = require('http'); /* Web Protocol */

const hostname = '127.0.0.1'; /* The Hosting IP */
const port = 3000; /* Port for Client/Server connection */

/* This below code block will create a constant variable for the server reference */
const server = http.createServer((req, res) => {
  res.statusCode = 200; /* Status Code for Successful Connection */
  res.setHeader('Content-Type', 'text/plain'); /* HTTP Header for Connection Context */
  res.end('Hello World'); /* Page Content */
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

[_NodeJS_](https://nodejs.dev/en/learn/)


---

Talk about Async! How does it work, what does it mean to leave the main thread, etc.