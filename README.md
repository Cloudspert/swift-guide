# OpenStack Swift Guide (rclone, Python, PHP, Java)

This guide explains how to use **OpenStack Swift** with **rclone**, **Python**, **PHP**, and **Java**, using the following Swift configuration (Blomp-style).

## Swift Configuration

```ini
[blomp]
type = swift
env_auth = false
auth = https://authenticate.ain.net
auth_version = 2
user = email
key = password
tenant = storage
```

---

## 1. rclone + OpenStack Swift

### 1.1 Install rclone

```bash
curl https://rclone.org/install.sh | sudo bash
```

### 1.2 Configure rclone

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

### 1.3 Common rclone Commands

```bash
rclone lsd blomp:
rclone ls blomp:my-container
rclone copy file.txt blomp:my-container
rclone copy blomp:my-container/file.txt .
rclone sync ./localdir blomp:my-container
```

---

## 2. Python + OpenStack Swift

### 2.1 Install Dependencies

```bash
pip install python-swiftclient python-keystoneclient
```

### 2.2 Connect to Swift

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

### 2.3 Upload / Download

```python
conn.put_object("my-container", "example.txt", open("example.txt","rb"))
headers, body = conn.get_object("my-container", "example.txt")
open("downloaded.txt","wb").write(body)
```

---

## 3. PHP + OpenStack Swift

```bash
composer require php-opencloud/openstack
```

```php
use OpenStack\OpenStack;

$openstack = new OpenStack([
    'authUrl' => 'https://authenticate.ain.net',
    'user' => ['name' => 'email', 'password' => 'password'],
    'scope' => ['project' => ['name' => 'storage']]
]);

$objectStore = $openstack->objectStoreV1();
```

---

## 4. Java + OpenStack Swift

```xml
<dependency>
  <groupId>org.openstack4j</groupId>
  <artifactId>openstack4j</artifactId>
  <version>3.11</version>
</dependency>
```

```java
OSClientV2 os = OSFactory.builderV2()
    .endpoint("https://authenticate.ain.net")
    .credentials("email", "password")
    .tenantName("storage")
    .authenticate();
```

---

## 5. Summary

This document provides working examples for integrating OpenStack Swift using multiple languages and tools.
