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
| tz | string | Converted to a valid timezone abbreviation before patching |
| created | Date | |
| description_privacy | string? | Either `public` or `private`; will accept and convert bools before patching |
| member_list_privacy | string? | See above |
| front_privacy | string? | See above |
| front_history_privacy | string? | See above |

## Methods
(TBA)