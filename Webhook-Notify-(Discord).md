JavaScript NodeJS:

```js
const fetch = require("node-fetch")
var statusurl = "https://uptime.hyrousek.tk/api/check?url="
var url = "https://uptime.hyrousek.tk"
var status = 400;

async function a() {
  setInterval(() => {
    var json = await (await fetch(statusurl + "" + url)).json();
    if(json.status_code !== status) {
      status = json.status_code
      // code send webhook
    } else if(json.status_code === status) {
     status = json.status_code
     return;
    }
  }, 1000)
}

a()