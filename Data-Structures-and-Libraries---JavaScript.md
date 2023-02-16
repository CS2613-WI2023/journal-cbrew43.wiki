## Describing a few important Data Structures in JavaScript
>This section will help with identifying the support JavaScript has. Is will handle questions like:
>* Is there a simple way to implement my problem?
>* How is the defined library supported/used?

---

#### Axios
>The axios library is a lightweight HTTP client. It will enable you to submit web requests to APIs and return responses. 

```JavaScript
const options = {
  method: 'POST',
  url: 'spepcific-host-url-for-api-connection',
  headers: {
    'content-type': 'application-content-type-in-header',
    'Accept-Encoding': 'application-encoding-in-header',
    'X-RapidAPI-Key': 'your-own-api-key',
    'X-RapidAPI-Host': 'desired-host'
  },
  data: encodedParams
};
axios.request(options).then(function (response) {
  console.log(response.data.data.detections[0][0]);
}).catch(function (error) {
  console.error(error);
});
```
```
The above code will submit the API request to the desired host.
It requires a configured API token.
This will be of type POST to the designated API configuration.
```


#### FileReader
>The FileReader Data Structure will enable you to use predefined file I/O operations with an easy to use object oriented definition:
```JavaScript
const fs = require('fs/promises') //Read files with fs
const f_data = await fs.readFile('file_name.txt', { encoding: 'utf8' });
let languages = f_data.split('\n')
for(let line in languages){
  let current = languages[line].split('\t')
  if(current[1] == lang){
    return current[0].trim()
  }
}
```