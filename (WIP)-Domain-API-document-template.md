For documenting API domains and endpoints, each domain should be **one** file. Use the following template when adding a new domain.

## Base template
````md
# (Resource Name) API

## Overview
(Briefly describe what this endpoint group does and why it exists. Example: “Manages user shipping addresses for checkout and order fulfillment.”)

---

## Base URL
```
/api/<resource>
```

(Add any relevant endpoint descriptors below.)
````

For documenting different types of API calls, pick and choose from the following templates:

## GET template
````md
## GET: (brief description. Example: "All users")
```
/<path>/{exampleVariable}
```

### Path variables (If any)
| Parameter         | Type   | Description             |
| ----------------- | ------ | ----------------------- |
| `exampleVariable` | string | (Optional description.) |

### Authorization
(Describe the authorization rules requests must abide by or specify "None.")

### Error handling
(List expected errors the method might throw with their codes.)

````

## POST template
````md
## POST: (brief description. Example: "Create user")
```
/<path>/{exampleVariable}
```

### Path variables (If any)
| Parameter         | Type   | Description             |
| ----------------- | ------ | ----------------------- |
| `exampleVariable` | string | (Optional description.) |

### Request body
| Field    | Type   | Required | Description             |
| -------- | ------ | -------- | ----------------------- |
| `field1` | string | Yes/No   | (Optional description.) |

### Authorization
(Describe the authorization rules requests must abide by or specify "None.")

### Error handling
(List expected errors the method might throw with their codes.)

````

## PATCH template
````md
## PATCH: (brief description. Example: "Change password")
```
/<path>/{exampleVariable}
```

### Path variables (If any)
| Parameter         | Type   | Description             |
| ----------------- | ------ | ----------------------- |
| `exampleVariable` | string | (Optional description.) |

### Request body (if empty, specify empty instead of the table.)
| Field    | Type   | Required | Description             |
| -------- | ------ | -------- | ----------------------- |
| `field1` | string | Yes/No   | (Optional description.) |

### Authorization
(Describe the authorization rules requests must abide by or specify "None.")

### Error handling
(List expected errors the method might throw with their codes.)

````

## DELETE template
````md
## DELETE: (brief description. Example: "User")
```
/<path>/{exampleVariable}
```

### Path variables (If any)
| Parameter         | Type   | Description             |
| ----------------- | ------ | ----------------------- |
| `exampleVariable` | string | (Optional description.) |

### Authorization
(Describe the authorization rules requests must abide by or specify "None.")

### Error handling
(List expected errors the method might throw with their codes.)

````