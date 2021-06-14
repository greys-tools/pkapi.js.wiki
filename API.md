# The API Instance
You can get started by `import`ing the library and creating a `new` instance:
```
import PKAPI from 'pk.js";
const api = new PKAPI();'
```

## Options
| key | description | optional? | default |
|-----|-------------|-----------|---------|
| base_url | The URL for accessing the API, eg. `localhost:8080` for local testing | yes | `https://api.pluralkit.me` |
| version | The version of the API to use | yes | `1` |
| token | A system token to use for authorizing requests | yes | `undefined` |

**Note:** A token being given here will **always** override tokens used in options/arguments. 
Only set the token if you're *only* planning to affect one system with this instance!
## Methods
### **getSystem(opts)**

Used for fetching a system

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | An account or system ID | no - *unless* using token |
| token | A token to use for authing the request | yes - *unless* not using ID |

**Returns**
A new `System` object

**Errors**
Throws for the following reasons:
- ID not supplied
- System not found (ID or token invalid)

### **getAccount(opts)**

Shortcut for getting a system with their account ID; works the same as above

### **patchSystem(data)**

Patches a system


**Options**
| key | description | optional? |
|-----|-------------|-----------|
| token | A token used for authing the request | no |
| [system data] | The data to patch the system with. See `Systems` below for keys | yes |

**Note:** All keys should be top level on the object, eg: `{token: "", name: "Test"}`