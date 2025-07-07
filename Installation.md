# proxy-checker Installation

To use **proxy-checker** as a global command anywhere on your system without prefixing with `sh` or `source`, follow these steps:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/yuzaiakira/proxy-checker.git
   cd proxy-checker
   ```

2. **Make the script executable:**

   ```bash
   chmod +x proxy-checker.sh
   ```

3. **Move the script to a directory in your PATH, for example `/usr/local/bin`:**

   ```bash
   sudo mv proxy-checker.sh /usr/local/bin/proxy-checker
   ```

4. **Now you can run `proxy-checker` directly from any terminal:**

   ```bash
   proxy-checker --help
   ```

> **Note:** For environment variable exports to affect your current shell session, use `source proxy-checker` or integrate the script call into your shell profile (e.g., `.bashrc`, `.zshrc`) accordingly.
