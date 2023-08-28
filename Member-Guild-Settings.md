# Member Guild Settings
### V2 only
These can't be instantiated directly. See the API page for getting them

## Properties
See PK's [docs](https://pluralkit.me) for more info on each property

| key | type | notes |
|-----|------|-------|
| guild | string | not present in API itself- added when instantiated |
| member | string | not present in API itself- added when instantiated |
| display_name | string | |
| avatar_url | string | validated before patching |
| keep_proxy | boolean | |

## Methods
> **Note:** While some token arguments are marked as *not* optional, if the API instance has a token attached then it can be omitted

### patch(token)
Patches Settings with object's current values

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | no |

**Returns**  
Updated System Guild Settings object, with the patched values

**Errors**  
Throws for the following:
- Token invalid
- Data invalid

### verify()
Verifies the object's properties. Intended for internal use

**Returns**  
A plain object with verified and properly transformed props

**Errors**  
Errors for any property that isn't valid- returns all errors as a string when finished verifying