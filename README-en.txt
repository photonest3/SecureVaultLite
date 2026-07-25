这里是为你准备的英文版 README.md，在措辞上参考了国际开源社区的规范（地道、简洁、专业），你可以直接保存为 README.en.md 或替换原来的文件。

# SecureVaultLite

A lightweight local batch file encryption utility built with **C++** and **SQLite**.  
Designed to securely encrypt and manage personal sensitive files (such as photos, documents, etc.) with ease.

## 📌 Introduction

In daily life, we often need to protect private photos and documents from unauthorized access. **SecureVaultLite** leverages robust cryptographic algorithms and uses a local SQLite database to keep track of file metadata, enabling "one-click" batch encryption and decryption. All keys and operations are processed strictly on your local machine—**nothing is ever uploaded to the cloud**, ensuring true data sovereignty.

## ✨ Features

- **Multiple Encryption Algorithms**: Supports both **AES-256** (Advanced Encryption Standard) and **Blowfish**, allowing you to choose based on your security/speed needs.
- **Batch Processing**: Recursively scans and encrypts files in bulk from a specified directory.
- **Metadata Management**: Uses an embedded **SQLite** database to record original filenames, encryption timestamps, hashes, and algorithms for accurate future decryption.
- **Native C++**: Zero heavy runtime dependencies; easily cross-compiles on Windows, Linux, and macOS.
- **Anti-Brute Force**: Implements PBKDF2 key derivation to resist weak-password attacks.

## 🛠️ Tech Stack

| Category | Technology |
| :--- | :--- |
| Language | C++17 |
| Database | SQLite3 |
| Crypto | OpenSSL (AES-256-CBC / Blowfish-CBC) |
| Build System | CMake |

## 📂 Project Structure

text
SecureVaultLite/
├── src/
│   ├── main.cpp           # Entry point & CLI interface
│   ├── crypto/            # AES & Blowfish wrapper classes
│   ├── database/          # SQLite handler
│   └── utils/             # File traversal, hashing utilities
├── third_party/           # Dependencies (sqlite3.c / openssl headers)
├── CMakeLists.txt         # Build configuration
└── README.md


## 🚀 Quick Start

### 1. Prerequisites
Make sure the following are installed on your system:
- CMake >= 3.10
- OpenSSL development library
- A C++17 compliant compiler (GCC / Clang / MSVC)

### 2. Build

bash
git clone https://github.com/yourusername/SecureVaultLite.git
cd SecureVaultLite
mkdir build && cd build
cmake ..
make -j4


### 3. Usage Examples

#### Batch Encrypt Photos
bash
./SecureVaultLite encrypt \
  --input ./my_photos/ \
  --output ./encrypted_vault/ \
  --algo aes \
  --password your_strong_password


#### Batch Decrypt Files
bash
./SecureVaultLite decrypt \
  --vault ./encrypted_vault/ \
  --output ./restored_photos/ \
  --password your_strong_password


> ⚠️ **Warning**: If you lose your password, the encrypted data cannot be recovered. Please keep it safe.

## 🗃️ Database Schema (SQLite)

The program automatically generates a `vault.db` file in the output directory with the following schema:

sql
CREATE TABLE files (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    original_name TEXT NOT NULL,
    encrypted_name TEXT NOT NULL,
    algorithm TEXT NOT NULL,      -- 'AES' or 'BLOWFISH'
    salt BLOB,                   -- Salt for key derivation
    iv BLOB,                     -- Initialization vector
    file_hash TEXT,              -- SHA-256 checksum
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);


## 🔒 Security Notes

1. **AES vs. Blowfish**:
   - **AES-256** is the industry-standard symmetric cipher and is recommended for long-term archival.
   - **Blowfish** offers faster processing and can be used for legacy compatibility or less critical data.
2. This project uses **CBC mode** combined with randomized IVs to prevent pattern leakage (identical plaintexts will not produce identical ciphertexts).
3. Passwords and raw keys are never stored in plain text; only verification tokens derived from your passphrase are recorded.

## 📝 Roadmap

- [ ] Support for modern AEAD ciphers (e.g., ChaCha20-Poly1305)
- [ ] Graphical User Interface (Qt or ImGui)
- [ ] Incremental encryption (only process modified files)
- [ ] Secure file shredding (safe deletion of original plaintext files)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/yourusername/SecureVaultLite/issues).

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

*Disclaimer: This tool is intended solely for legal personal data protection. Please do not use it for any unlawful purposes. The author assumes no liability for any misuse or data loss.*


📝 翻译与本地化细节说明

为了符合英文技术文档的阅读习惯，我在翻译时做了以下优化：
1. 术语准确：将“一键批量加密”意译为 "one-click" batch encryption（更符合英文语境）；将“元数据”准确对应为 metadata。
2. 语气专业：使用了开源社区标准的 Prerequisites、Roadmap、Disclaimer 等板块。
3. 代码规范：保留了原有的 Bash/C++ 代码块标记，确保复制到 GitHub/GitLab 能完美渲染。

你可以把中文版命名为 README.md，英文版命名为 README.en.md，放在同一个仓库里，或者在 GitHub 上通过设置 docs/ 文件夹来做国际化。

需要我顺便帮你生成一个简洁的 MIT LICENSE 英文模板，或者帮你润色一下项目里的 --help 命令行提示文案吗？