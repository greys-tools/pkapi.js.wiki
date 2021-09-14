# Member Objects
Members can't be instantiated directly; see the API page for getting them

## Properties
See PK's [docs](https://pluralkit.me) for more info on each property

| key | type | notes |
|-----|------|-------|
| id | string | |
| name | string | |
| display_name | string? | |
| description | string? | |
| pronouns | string? | |
| color | string? | validated using [tinycolor2](https://npmjs.com/package/tinycolor2); accepts anything tc does |
| avatar_url | string? | validated before patching/creating |
| banner | string? | Validated before patching |
| birthday | Date? | validated using [chrono-node](https://npmjs.org/package/chrono-node) |
| proxy_tags | Object[] | see table below |
| keep_proxy | bool | |
| created | Date | |
| visibility | string? | `public`, `private`, or a bool (true = public) |
| name_privacy | string? | see above |
| description_privacy | string? | see above |
| avatar_privacy | string? | see above |
| birthday_privacy | string? | see above |
| pronoun_privacy | string? | see above |
| metadata_privacy | string? | see above |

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
New Member object with the patched properties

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

### verify()
Verifies the member's properties. Intended for internal use

**Returns**  
A plain object with verified and properly transformed props

**Errors**  
Errors for any property that isn't valid- returns all errors as a string when finished verifying