# System Objects
Systems can't be instantiated directly; see the API page for getting them

## Properties
See PK's [docs](https://pluralkit.me) for more info on each property
| key | type | notes |
|-----|------|-------|
| id | string | |
| name | string? | |
| description | string? | |
| tag | string?| |
| avatar_url | string? | Validated before patching |
| banner | string? | Validated before patching |
| tz | string | Converted to a valid timezone abbreviation before patching |
| created | Date | |
| description_privacy | string? | `public`, `private`, or a bool (true = public) |
| member_list_privacy | string? | See above |
| front_privacy | string? | See above |
| front_history_privacy | string? | See above |

## Methods
> **Note:** While some token arguments are marked as *not* optional, if the API instance has a token attached then it can be omitted

### patch(token)
Patches the system using the object's properties

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | no |

**Returns**  
A System object with the updated info

**Errors**  
Throws for the following:
- Invalid data
- Token invalid

### getMember(id, token)
Fetches a member. Not locked to the current system

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| id | ID of the member to fetch | no |
| token | A token to auth the request | yes |

**Returns**  
A new Member object

**Errors**  
Throws for the following:
- ID not supplied
- Member not visible (auth failed)
- Member doesn't exist

### getMembers(token)
Fetches the member list

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | yes |

**Returns**  
A new Map of Member objects

**Errors**  
Throws for the following:
- ID not supplied
- Member list not visible (auth failed)

### createMember(data)
Creates a new member

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| token | A token to auth the request | no |
| [member data] | The data to patch the member with. See `Members` for keys | yes\* |

> \* = Keys are all optional

**Returns**  
A new Member object

**Errors**  
Throws for the following:
- Token not supplied
- Token incorrect (failed to auth)
- Invalid data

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

### getSwitches(token, raw)
Fetches the system's switches

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| token | A token to auth the request | yes |
| raw | Whether members should be resolved or not; true means **no** member objects

**Returns**  
An array of Switch objects, including a Map of full member objects (if `raw = false`)

**Errors**  
- No switches logged
- Switches not visible (auth failed)
- Member list not visible (auth failed; only if `raw = false`)

### getFronters(token)
Fetches the system's fronters

**Options**
| key | description | optional? |
|-----|-------------|-----------|
| token | A token to auth the request | yes |

**Returns** 
A Switch object with a Map of the full Member objects

**Errors**  
Throws for the following:
- ID not supplied
- No switches logged
- Fronters not visible (auth failed)

### verify()
Verifies the system's properties. Intended for internal use

**Returns**  
A plain object with verified and properly transformed props

**Errors**  
Errors for any property that isn't valid- returns all errors as a string when finished verifying