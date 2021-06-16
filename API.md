# The API Instance
You can get started by `import`ing the library and creating a `new` instance:
```js
import PKAPI from 'pkapi.js";
const api = new PKAPI();'
```

## Options
| key | description | optional? | default |
|-----|-------------|-----------|---------|
| base_url | The URL for accessing the API, eg. `localhost:8080` for local testing | yes | `https://api.pluralkit.me` |
| version | The version of the API to use | yes | `1` |
| token | A system token to use for authorizing requests | yes | `undefined` |

> **Note:** A token being given here will **always** override tokens used in options/arguments. 
Only set the token if you're *only* planning to affect one system with this instance!
## Methods
### getSystem(opts)
Fetches a system

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | An account or system ID | no - *unless* using token |
| token | A token to auth the request | yes - *unless* not using ID |
| fetch | An array of keys to also fetch | yes |

**Fetch keys**
| key | description |
|-----|-------------|
| members | Fetches system members, placing them into a Map by their IDs |
| fronters | Fetches the system's current fronters, using the Switch format |
| switches | Fetches an array of Switch objects for the system |

**Returns**  
A new `System` object

**Errors**  
Throws for the following reasons:
- ID and token not supplied
- System not found (ID or token invalid)

### getAccount(opts)

Shortcut for getting a system with their account ID; works the same as above

### patchSystem(data)
Patches a system

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| token | A token to auth the request | no |
| [system data] | The data to patch the system with. See `Systems` for keys | yes\* |

> **Note:** All keys should be top level on the object, eg: `{token: "", name: "Test"}`  
\* = Keys are all optional

**Returns**  
Returns a new System object

**Errors**  
Throws for the following:
- Token not supplied
- Token incorrect (failed to auth)
- Invalid system data (bad request or didn't pass lib's tests)

---

### createMember(data)
Creates a new member

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| token | A token to auth the request | no |
| [member data] | The data to patch the member with. See `Members` for keys | yes\* |

**Note:** This method works the same as above  
\* = Keys are all optional

**Returns**  
Returns new Member object

**Errors**  
Throws for the following:
- Token not supplied
- Token incorrect (failed to auth)
- Invalid member data (bad request or didn't pass lib's tests)

### getMember(opts)
Fetches a member

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | The ID of the member to get | no |
| token | A token to auth the request | yes |

**Returns**  
Returns a new Member object

**Errors**  
Throws for the following:
- ID not supplied
- Invalid ID (member not found)
- Member not visible (member privated, auth failed)

### getMembers(opts)
Fetches a system's members

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | The system's ID | no |
| token | A token to auth the request | yes |

**Returns**  
A Map of all the members, keyed by their ID

**Errors**  
Throws for the following:
- ID not supplied
- Member list not visible (auth failed)

### patchMember(data)
Patches a member

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | ID of the member to patch | no |
| token | A token to auth the request | no |
| [member data] | The data to patch the member with. See `Members` for keys | yes\* |

**Note:** This method works the same as creating a member and patching a system  
\* = Keys are all optional

**Returns**  
Returns new Member object

**Errors**  
Throws for the following:
- ID not supplied
- Token not supplied
- Token incorrect (failed to auth)
- Invalid system data (bad request or didn't pass lib's tests)

### deleteMember(opts)
Deletes a member

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | ID of the member to delete | no |
| token | A token to auth the request | no |

**Returns** 
Nothing

**Errors**  
Throws for the following:
- ID not supplied
- Token not supplied
- Token invalid (auth failed)

---

### createSwitch(data)
Creates a new switch

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| token | A token to auth the request | no |
| members | An array of Member IDs or objects to switch in | yes |

**Returns**  
Nothing

**Errors** 
Throws for the following:
- Token not supplied
- Token invalid (auth failed)

### getSwitches(opts)
Fetches a system's switches

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | ID of the system to get switches for | no |
| token | A token to auth the request | yes |
| raw | Whether members should be resolved or not; true means **no** member objects

**Returns**  
An array of Switch objects, including a Map of full member objects (if `raw = false`)

**Errors**  
- ID not supplied
- No switches logged
- Switches not visible (auth failed)
- Member list not visible (auth failed; only if `raw = false`)

### getFronters(opts)
Fetches a system's fronters

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | ID of the system to fetch fronters for | no |
| token | A token to auth the request | yes |

**Returns** 
A Switch object with a Map of the full Member objects

**Errors**  
Throws for the following:
- ID not supplied
- No switches logged
- Fronters not visible (auth failed)

---

### getMessage(opts)
Fetches a proxied message

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| id | ID of the message to fetch | no |
| token | A token to auth the request | yes |

**Returns**  
A new Message object, with full System and Member objects

**Errors**  
Throws for the following:
- ID not supplied
