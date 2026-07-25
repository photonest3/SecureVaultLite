下面是一个为你的项目量身定制的 README.md 示例。它兼顾了技术深度与规范性，采用了 Markdown 结构，你可以直接复制到项目根目录使用，也可以根据实际代码细节微调。



\# SecureVaultLite -- Encrypt Folder Files to Another Folder



一个基于 \*\*C++\*\* 和 \*\*SQLite\*\* 开发的轻量级本地批量文件加密工具。  

主要用于对个人隐私文件（如照片、文档等）进行高效的批量加密存储与安全管理。



\## 📌 项目简介



在日常生活中，我们常常需要对敏感照片或文档进行离线加密保护。\*\*SecureVaultLite\*\* 通过调用成熟的密码学算法，结合本地 SQLite 数据库记录文件元数据，实现了“一键批量加密/解密”的功能。所有密钥与操作均在本地完成，\*\*不上传任何云端\*\*，真正做到数据主权归用户自己。



\## ✨ 核心特性



\- \*\*多算法支持\*\*：同时支持 \*\*AES-256\*\*（高级加密标准）与 \*\*Blowfish\*\* 算法，可按需选择。

\- \*\*批量处理\*\*：支持指定文件夹，自动递归或遍历批量加密照片及常见文件。

\- \*\*元数据管理\*\*：利用 \*\*SQLite\*\* 轻量数据库记录原文件名、加密时间、哈希值及对应算法，方便后续精准解密。

\- \*\*C++ 原生开发\*\*：无沉重运行时依赖，跨平台编译（Windows / Linux / macOS）。

\- \*\*防暴力破解\*\*：内置 PBKDF2 密钥派生机制，防止弱口令被轻易破解。



\## 🛠️ 技术栈



| 类别 | 技术/库 |

| :--- | :--- |

| 编程语言 | C++17 |

| 数据库 | SQLite3 |

| 加密算法 | OpenSSL (AES-256-CBC / Blowfish-CBC) |

| 构建工具 | CMake |



\## 📂 项目结构



text

SecureVaultLite/

├── src/

│   ├── main.cpp           # 程序入口与 CLI 交互

│   ├── crypto/            # AES \& Blowfish 封装

│   ├── database/          # SQLite 操作封装

│   └── utils/             # 文件遍历、哈希计算等工具

├── third\_party/           # 依赖（如 sqlite3.c / openssl include）

├── CMakeLists.txt         # 构建配置

└── README.md





\## 🚀 快速开始



\### 1. 环境准备

确保你的系统已安装：

\- CMake >= 3.10

\- OpenSSL 开发库

\- C++17 兼容的编译器（GCC / Clang / MSVC）



\### 2. 编译项目

bash

git clone https://github.com/photonest3/SecureVaultLite.git

cd SecureVaultLite

mkdir build \&\& cd build

cmake ..

make -j4





\### 3. 使用示例



\#### 批量加密照片

bash

./SecureVaultLite encrypt \\

&#x20; --input ./my\_photos/ \\

&#x20; --output ./encrypted\_vault/ \\

&#x20; --algo aes \\

&#x20; --password your\_strong\_password





\#### 批量解密

bash

./SecureVaultLite decrypt \\

&#x20; --vault ./encrypted\_vault/ \\

&#x20; --output ./restored\_photos/ \\

&#x20; --password your\_strong\_password





> ⚠️ \*\*注意\*\*：密码一旦丢失无法找回，请务必妥善保管。



\## 🗃️ 数据库设计（SQLite）



程序会在输出目录自动生成一个 `vault.db` 文件，表结构如下：



sql

CREATE TABLE files (

&#x20;   id INTEGER PRIMARY KEY AUTOINCREMENT,

&#x20;   original\_name TEXT NOT NULL,

&#x20;   encrypted\_name TEXT NOT NULL,

&#x20;   algorithm TEXT NOT NULL,        -- 'AES' or 'BLOWFISH'

&#x20;   salt BLOB,                     -- 用于密钥派生的盐值

&#x20;   iv BLOB,                       -- 初始化向量

&#x20;   file\_hash TEXT,                -- SHA-256 校验值

&#x20;   created\_at DATETIME DEFAULT CURRENT\_TIMESTAMP

);





\## 🔒 安全说明



1\. \*\*AES vs Blowfish\*\*：

&#x20;  - \*\*AES-256\*\* 是目前公认的行业标准，安全性极高，推荐用于长期存档。

&#x20;  - \*\*Blowfish\*\* 加密速度较快，适合对老式设备或性能受限场景的兼容。

2\. 本项目采用 CBC 模式，配合随机 IV（初始化向量），有效防止相同明文生成相同密文。

3\. 密钥不会明文存储在数据库中，仅保存由口令派生的验证令牌。



\## 📝 TODO / 未来计划



\- \[ ] 支持更多算法（如 ChaCha20-Poly1305 提供 AEAD 认证加密）

\- \[ ] 增加 GUI 界面（Qt 或 ImGui）

\- \[ ] 支持增量加密（只加密修改过的文件）

\- \[ ] 增加文件粉碎（安全删除原文件）功能



\## 📄 开源协议



本项目基于 MIT License 开源，欢迎提交 Issue 和 Pull Request。



\---



\*Disclaimer: 本工具仅供合法的个人数据保护用途，请勿用于非法目的。使用本软件产生的一切法律责任由使用者自行承担。\*





💡 给你的小建议



1\. 真实路径替换：记得把示例里的 https://github.com/photonest3/... 换成你自己的仓库地址。

2\. 依赖说明：如果你是用 vcpkg 或 conan 管理 OpenSSL/SQLite 的，可以在 README 里补充一行安装命令（例如 vcpkg install openssl sqlite3），让其他开发者更容易复现你的构建环境。

3\. CLI参数调整：如果你的命令行参数设计跟示例不太一样，按实际改一下 --input、--algo 这些部分即可。



需要我帮你把这个 README 进一步细化，比如补充具体的 C++ 代码片段（例如如何用 OpenSSL EVP 接口写 AES 加密函数），或者帮你写一个配套的 CMakeLists.txt 吗？

