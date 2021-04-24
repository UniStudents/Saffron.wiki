**To use saffron, you will need to require it from a separate NodeJS App.**

To install it, use:
`npm i @poiw-org/saffron` or - if you are fancy: `yarn add @poiw-org/saffron`.<br/><br/>
Then, you can import it using: <br/><br/>
**ES6**
```
import saffron from "@poiw-org/saffron"
```
**ES5**
```
const saffron = require("poiw-org/saffron")
```
and then, write your desired configuration in a `saffron.json` file and save it at your project's root folder.
Finally, initialize saffron using:
```
await saffron.initialize()
```

## Alternative initialization methods:
### Direct hydration with an `Object`
```
//This is the JSON object that would normally be under saffron.json
const configuration = {  
    database: {...}
}

saffron.initialize(configuration) 
```
### Hydration with a path `String` that leads to a configuration file somewhere in the filesystem.

```
const path = "/path/to/your/configuration/file"

saffron.initialize(path) 
```