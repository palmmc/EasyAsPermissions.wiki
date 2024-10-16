***
# Permissions
Every permission consists of a few properties that define its appearance and how it can be used.
<br>These properties are called **Attributes**.

Understanding how attributes work will allow you to create objects that work as you intend them to.
***
# Attributes
Here is a list of each currently supported attribute, and how it can be used.
- ## Name
     > Defines the functional id of the permission.
     > <br>**Type:** `str` | `string`
  - #### Example:
    `easyas.permission.example`
- ## Description
     > Defines the display description for the permission.
     > <br>**Type:** `str` | `string`
  - #### Example:
    `Example permission.`
- ## Default
     > Determines the default access level for this permission (who can use it).
     > <br>**Type:** `str` | `string`
  - #### Format:
    **Available:**
    > - `op` - Only operators can use this.
    > - `all` - All players can use this.
  - #### Example:
    `op`
***
> `?` - To apply permissions to commands, consider trying **[EasyAsCommands](/palmmc/EasyAsCommands)**.