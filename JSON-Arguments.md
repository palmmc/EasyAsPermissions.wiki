***
# JSON Arguments
For editing and creating permissions directly as JSON, you'll have to write everything out manually. Here is the documentation for how new additions should be formatted.


***
## Main JSON Format
> Permissions data consists of two parts; `permissions`, which defines the custom permissions, and `roles`, which define groups of permissions.
```json
{
    "permissions": {},
    "roles": {}
}
```
***
## Permissions JSON Format
> Each permissions object is defined by a key, which is the name of the permission. The object then contains the permission attributes.
> <br>`?` - For more information about permission attributes, see the wiki page [Permission Attributes](/palmmc/EasyAsPermissions/wiki/Permission-Attributes).
>
> ### Types:
> `"description"` - `str | string`
> 
> `"default"` - `"all" | "op"`
> <br><br>
```json
    "easyas.permission.example": {
        "description": "Example permission.",
        "default": "all"
    }
```
***
## Roles JSON Format
> The roles object contains a list of every role.
> 
> Each role object is defined by a key, which is the name of the role.<br>
> The object then contains lists of the permissions and names of players belonging to the role.
>
> `?` - For more information about role attributes, see the wiki page [Role Attributes](/palmmc/EasyAsPermissions/wiki/Role-Attributes).
>
> ### Types:
> `"permissions"` - `list[str] | string[]`
> 
> `"players"` - `list[str] | string[]`
> <br><br>
```json
    "example": {
        "permissions": [
            "easyas.permission.example"
        ],
        "players": [
            "Vincent"
        ]
    },
```
***
## Example Configuration
```json
{
    "permissions": {
        "easyas.permission.example": {
            "description": "Example permission.",
            "default": "all"
        }
    },
    "roles": {
        "example": {
            "permissions": [
                "easyas.permission.example"
            ],
            "players": [
                "Vincent"
            ]
        }
    }
}
```
***
