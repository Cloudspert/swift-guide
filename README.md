# OpenStack Swift Guide 
This guide explains how to use **OpenStack Swift** with **rclone**, **Python**, and **PHP**, using the following Swift configuration (Blomp-style).

## 1. rclone

```bash
rclone config
```

Use the following values:

- **Storage**: `swift`
- **env_auth**: `false`
- **auth**: `https://authenticate.ain.net`
- **user**: `email`
- **key**: `password`
- **tenant**: `storage`
- **auth_version**: `2`

### Common rclone Commands

```bash
rclone lsd blomp:
rclone ls blomp:my-container
rclone copy file.txt blomp:my-container
rclone copy blomp:my-container/file.txt .
rclone sync ./localdir blomp:my-container
```

---

## 2. Python

```python
from swiftclient.client import Connection

conn = Connection(
    authurl="https://authenticate.ain.net",
    user="email",
    key="password",
    tenant_name="storage",
    auth_version="2"
)
```

Upload/download objects from swift

```python
conn.put_object("my-container", "example.txt", open("example.txt","rb"))
headers, body = conn.get_object("my-container", "example.txt")
open("downloaded.txt","wb").write(body)
```

## 3. PHP

```php
use OpenStack\OpenStack;

$openstack = new OpenStack([
    'authUrl' => 'https://authenticate.ain.net',
    'user' => ['name' => 'email', 'password' => 'password'],
    'scope' => ['project' => ['name' => 'storage']]
]);

$objectStore = $openstack->objectStoreV1();
```
