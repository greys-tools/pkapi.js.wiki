# Member Objects
Members can't be instantiated directly; see the API page for getting them

## Properties
See PK's [docs](https://pluralkit.me) for more info on each property

| key | type | notes |
|-----|------|-------|
| id | string | |
| uuid | string | |
| system | string | |
| name | string | required on creation |
| display_name | string? | |
| color | string? | validated using [tinycolor2](https://npmjs.com/package/tinycolor2); accepts anything tc does |
| birthday | Date? | validated using [chrono-node](https://npmjs.org/package/chrono-node) |
| pronouns | string? | |
| avatar_url | string? | validated before patching |
| webhook_avatar_url | string? | validated before patching |
| banner | string? | validated before patching |
| description | string? | |
| created | Date | |
| proxy_tags | Object[] | see table below |
| keep_proxy | bool | |
| tts | bool | |
| autoproxy_enabled | bool | |
| message_count | int? | |
| last_message_timestamp | Date? | |
| privacy | Object | validated before patching |

**Privacy object**
*For patching, all can be set to `public`, `private`, or a bool (true = public)*
| key | type |
|-----|------|
| visibility | string? |
| name_privacy | string? |
| description_privacy | string? |
| birthday_privacy | string? |
| pronoun_privacy | string? |
| avatar_privacy | string? |
| metadata_privacy | string? |
| proxy_privacy | string? |

**Proxy tags**
| key | type |
|-----|------|
| prefix | string? |
| suffix | string? |

## Methods
> **Note:** While some token arguments are marked as *not* optional, if the API instance has a token attached then it can be omitted

### patch(token)
Patches the member using the member's properties

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | no |

**Returns**  
Updated Member object with the patched properties

**Errors**  
Throws for the following:
- Invalid data
- Token invalid

### delete(token)
Deletes the member

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | no |

**Returns**  
Nothing

**Errors**  
Throws for the following:
- Token invalid

### getGroups(token) [v2 only]
Fetches the member's groups

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | yes |

**Returns**  
A Map of Group objects, keyed by their IDs. Also sets the `groups` property of the member

**Errors**  
Throws for the following:
- Token invalid

### addGroups(groups, token) [v2 only]
Adds groups to the member

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| groups | Array of group IDs | no |
| token | A token to auth the request | no |

**Returns**  
New Map of Group objects, keyed by their IDs. Also updates the `groups` property of the member

**Errors**  
Throws for the following:
- Token invalid
- Group ID(s) invalid (not found)

### removeGroups(groups, token) [v2 only]
Removes groups from the member

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| groups | Array of group IDs | no |
| token | A token to auth the request | no |

**Returns**  
New Map of Group objects, keyed by their IDs. Also updates the `groups` property of the member

**Errors**  
Throws for the following:
- Token invalid
- Group ID(s) invalid (not found)

### setGroups(groups, token) [v2 only]
Sets groups for the member

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| groups | Array of group IDs | no |
| token | A token to auth the request | no |

**Returns**  
New Map of Group objects, keyed by their IDs. Also updates the `groups` property of the member

**Errors**  
Throws for the following:
- Token invalid
- Group ID(s) invalid (not found)

### getGuildSettings(guild, token) [v2 only]
Fetches guild settings for the member

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| guild | ID of the guild to get settings for | no |
| token | A token to auth the request | no |

**Returns**  
A new MemberGuildSettings object

**Errors**  
Throws for the following:
- Token invalid
- Guild ID invalid (not found)

### verify()
Verifies the member's properties. Intended for internal use

**Returns**  
A plain object with verified and properly transformed props

**Errors**  
Errors for any property that isn't valid- returns all errors as a string when finished verifying