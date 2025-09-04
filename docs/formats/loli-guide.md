# LoliScript (.loli) Configuration Guide

LoliScript is a powerful scripting language for OpenBullet configurations that provides more flexibility than JSON-based formats. It uses a syntax similar to programming languages with variables, functions, and control structures.

## Basic Syntax

LoliScript uses a simple, readable syntax:

```
# Comments start with #
VARIABLE = "value"
FUNCTION(param1, param2)
```

## Core Concepts

### Variables
```loli
USERNAME = "<USERNAME>"
PASSWORD = "<PASSWORD>"
USERAGENT = "<USERAGENT>"
```

### Functions
```loli
# HTTP Request
REQUEST POST "https://example.com/login"
    HEADER "Content-Type: application/x-www-form-urlencoded"
    HEADER "User-Agent: " + USERAGENT
    BODY "username=" + USERNAME + "&password=" + PASSWORD
END
```

### Control Structures
```loli
IF RESPONSE CONTAINS "success"
    LOG "Login successful"
ELSE
    LOG "Login failed"
END
```

## Tutorial: Basic Login Script

### Step 1: Variable Declaration
```loli
# Configuration Info
CONFIG NAME = "Instagram Login Checker"
CONFIG AUTHOR = "Your Name"
CONFIG VERSION = "1.0"

# Input variables
USERNAME = "<USERNAME>"
PASSWORD = "<PASSWORD>"
USERAGENT = "<USERAGENT>"
```

### Step 2: Initial Request (Get CSRF)
```loli
REQUEST GET "https://www.instagram.com/"
    HEADER "User-Agent: " + USERAGENT
END

PARSE "<SOURCE>" LR "csrf_token\":\"([^\"]+)" -> CSRF
```

### Step 3: Login Request
```loli
REQUEST POST "https://www.instagram.com/accounts/login/ajax/"
    HEADER "Content-Type: application/x-www-form-urlencoded"
    HEADER "X-CSRFToken: " + CSRF
    HEADER "X-Instagram-AJAX: 1"
    HEADER "X-IG-App-ID: 936619743392459"
    HEADER "User-Agent: " + USERAGENT
    BODY "enc_password=#pwd=" + PASSWORD + ":" + TIMESTAMP + "&username=" + USERNAME
END
```

### Step 4: Response Validation
```loli
IF <SOURCE> CONTAINS "\"authenticated\":true"
    KEYCHECK SUCCESS
    LOG "Login successful for " + USERNAME
ELSE IF <SOURCE> CONTAINS "checkpoint_required"
    KEYCHECK FAIL
    LOG "Checkpoint required"
ELSE
    KEYCHECK FAIL
    LOG "Login failed"
END
```

## Advanced Features

### Loops
```loli
FOR i = 1 TO 3
    REQUEST GET "https://api.example.com/data?page=" + i
    END
    # Process response
END
```

### Functions
```loli
FUNCTION Login(username, password)
    # Login logic here
    RETURN result
END

result = Login(USERNAME, PASSWORD)
```

### Error Handling
```loli
TRY
    REQUEST POST "https://example.com/api"
    END
CATCH
    LOG "Request failed: " + ERROR
    RETRY 3
END
```

## Built-in Functions

### String Functions
- `LEN(string)` - Get string length
- `SUBSTR(string, start, length)` - Extract substring
- `REPLACE(string, old, new)` - Replace text
- `REGEX(string, pattern)` - Extract with regex

### Utility Functions
- `TIMESTAMP` - Current timestamp
- `RANDOM(min, max)` - Random number
- `SLEEP(ms)` - Delay execution
- `LOG(message)` - Write to log

## Best Practices

1. **Use meaningful variable names** for clarity
2. **Add comments** to explain complex logic
3. **Handle errors gracefully** with TRY/CATCH blocks
4. **Use functions** to organize reusable code
5. **Test scripts incrementally** during development

## Common Patterns

### Cookie Management
```loli
REQUEST GET "https://example.com/"
END

COOKIES = GETCOOKIES()
# Use cookies in subsequent requests
```

### JSON Parsing
```loli
PARSE "<SOURCE>" JSON "$.data.token" -> TOKEN
PARSE "<SOURCE>" JSON "$.user.id" -> USER_ID
```

### File Operations
```loli
READFILE "proxies.txt" -> PROXIES
# Use proxies in requests
```

## Example Complete Script

See `examples/loli/instagram_login.loli` for a complete working example.

## Related Resources

- [Directory Structure Guide](../structure.md)
- [OpenBullet (.opk) Guide](opk-guide.md) - For JSON-based configs
- [Examples Directory](../../examples/loli/)