# System Settings Objects
System settings can't be instantiated directly; see the API page for getting them

## Properties
See PK's [docs](https://pluralkit.me) for more info on each property
| key | type | notes |
|-----|------|-------|
| timezone | string | Converted to a valid tz before patching |
| pings_enabled | boolean | |
| latch_timeout | int | The number of hours before latch times out |
| member_default_private | boolean | Does *not* affect member creation from the API |
| group_default_prviate | boolean | Does *not* affect group creation from the API |
| show_private_info | boolean | |
| member_limit | int | Read-only, cannot be patched |
| group_limit | int | Read-only, cannot be patched |

## Methods
> **Note:** While some token arguments are marked as *not* optional, if the API instance has a token attached then it can be omitted

### patch(token)
Patches using the object's properties

**Arguments**
| name | description | optional? |
|------|-------------|-----------|
| token | A token to auth the request | yes |

**Returns**  
A SystemSettings object with the updated info

**Errors**  
Throws for the following:
- Invalid data
- Token invalid

### verify()
Verifies the object's properties. Intended for internal use

**Returns**  
A plain object with verified and properly transformed props

**Errors**  
Errors for any property that isn't valid- returns all errors as a string when finished verifying