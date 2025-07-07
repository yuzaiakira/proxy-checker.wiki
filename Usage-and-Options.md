
# Usage and Options

```bash
proxy-checker [OPTIONS]
```

| Option          | Description                                                                |
| --------------- | -------------------------------------------------------------------------- |
| `--host <host>` | Set proxy host (default: `127.0.0.1`)                                      |
| `--port <port>` | Set proxy port (default: `10808`)                                          |
| `--type <type>` | Set proxy type (`socks5`, `socks5h`, `http`, `https`) (default: `socks5h`) |
| `-s`, `--save`  | Save the current proxy configuration as default                            |
| `--reset`       | Unset all proxy environment variables                                      |
| `--status`      | Show proxy status only without changing environment variables              |
| `--debug`       | Show detailed debug information                                            |
| `-h`, `--help`  | Show help message                                                          |

---

### Examples

* **Check default proxy and set environment variables:**

  ```bash
  source proxy-checker
  ```

* **Check a custom proxy and save settings:**

  ```bash
  source proxy-checker --host 192.168.1.100 --port 9050 --type socks5 --save
  ```

* **Show proxy status only:**

  ```bash
  proxy-checker --status
  ```

* **Reset (unset) all proxy environment variables:**

  ```bash
  proxy-checker --reset
  ```

* **Enable debug output:**

  ```bash
  proxy-checker --debug
  ```
