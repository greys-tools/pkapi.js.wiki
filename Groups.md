# Group Objects
### V2 only
Groups can't be instantiated directly; see the API page for getting them

## Properties
See PK's [docs](https://pluralkit.me) for more info on each property

| key | type | notes |
|-----|------|-------|
| id | string | |
| uuid | string | |
| name | string | required on creation |
| system | string? | available when `getGroup()` is used |
| display_name | string? | |
| description | string? | |
| icon | string? | validated before patching |
| banner | string? | validated before patching |
| color | string? | validated before patching |
| created | Date | |
| privacy | Object | validated before patching |
| members | Array\<string\>\|Map\<Member\>? | fetched manually or when `with_members` is supplied (see: `System.getGroups()`)

**Privacy object**
*For patching, all can be set to `public`, `private`, or a bool (true = public)*
| key | type |
|-----|------|
| name_privacy | string? |
| description_privacy | string? |
| icon_privacy | string? |
| list_privacy | string? |
| metadata_privacy | string ? |
| visibility | string? |

## Methods
> **Note:** While some token arguments are marked as *not* optional, if the API instance has a token attached then it can be omitted

### patch(token)
Patches the group using the object's properties

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | no |

**Returns**  
Updated Group object with patched properties

**Errors**  
Throws for the following:
- Token invalid
- Invalid data

### delete(token)
Deletes the group

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | no |

**Returns**  
Nothing

**Errors**  
Throws for the following:
- Token invalid

### getMembers(token) [v2 only]
Fetches the group's members

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | yes |

**Returns**  
A Map of Member objects, keyed by their IDs. Also sets the `members` property of the group

**Errors**  
Throws for the following:
- Token invalid

### addMembers(members, token) [v2 only]
Adds members to the group

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| members | Array of member IDs | no |
| token | A token to auth the request | no |

**Returns**  
New Map of Member objects, keyed by their IDs. Also updates the `members` property of the group

**Errors**  
Throws for the following:
- Token invalid
- Member ID(s) invalid (not found)

### removeMembers(members, token) [v2 only]
Removes members from the group

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| members | Array of member IDs | no |
| token | A token to auth the request | no |

**Returns**  
New Map of Member objects, keyed by their IDs. Also updates the `members` property of the group

**Errors**  
Throws for the following:
- Token invalid
- Member ID(s) invalid (not found)

### setMembers(members, token) [v2 only]
Sets members for the group

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| members | Array of member IDs | no |
| token | A token to auth the request | no |

**Returns**  
New Map of Member objects, keyed by their IDs. Also updates the `members` property of the group

**Errors**  
Throws for the following:
- Token invalid
- Member ID(s) invalid (not found)

### verify()
Verifies the group's properties. Intended for internal use

**Returns**  
A plain object with verified and properly transformed props

**Errors**  
Errors for any property that isn't valid- returns all errors as a string when finished verifying