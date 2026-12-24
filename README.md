# Rust-Kingbase

Rust-Kingbase 是面向 KingbaseES（人大金仓数据库）的 Rust 驱动，提供同步和基于 Tokio 的异步客户端。驱动支持 KingbaseES 的连接 URL、认证和 SQL 参数绑定。

## 组件

| 组件 | 用途 |
| --- | --- |
| [`kingbase`](kingbase/src/lib.rs) | 同步客户端 |
| [`tokio-kingbase`](tokio-kingbase/src/lib.rs) | 基于 Tokio 的异步客户端 |
| [`kingbase-types`](kingbase-types/src/lib.rs) | Rust 与数据库类型之间的转换 |
| [`kingbase-native-tls`](kingbase-native-tls/src/lib.rs) | 通过 `native-tls` 提供 TLS 连接 |
| [`kingbase-openssl`](kingbase-openssl/src/lib.rs) | 通过 OpenSSL 提供 TLS 连接 |

## 从源码编译

各组件的 `Cargo.toml` 声明最低 Rust 版本为 `1.85`。编译需要 Rust、Cargo 和目标平台可用的链接器。Debian / Ubuntu 上可安装 `build-essential`。

```sh
git clone https://github.com/king-db/rust-kingbase.git
cd rust-kingbase
```

按需执行以下构建命令。`--locked` 使用仓库已有的 `Cargo.lock`。

| 构建目标 | 命令 | 额外依赖 |
| --- | --- | --- |
| 同步驱动，使用普通登录 | `cargo build --release --locked -p kingbase` | 默认构建无需 OpenSSL |
| 异步驱动，使用普通登录 | `cargo build --release --locked -p tokio-kingbase` | 默认构建无需 OpenSSL，保留 Tokio 网络运行时 |
| 全工作区，包含 TLS 组件 | `cargo build --release --locked --workspace` | 需要 OpenSSL 开发库。Debian / Ubuntu 可安装 `pkg-config` 和 `libssl-dev` |
| 同步驱动，使用 `kcert` 或 `kcert_scram` | `cargo build --release --locked -p kingbase --features with-kingbase-cert` | 需要 OpenSSL 开发库。异步应用将包名改为 `tokio-kingbase` |

机器没有 OpenSSL 时，可选单独构建默认的同步或异步驱动。应用依赖中只加入所选驱动，使用下面的普通连接示例。数据库必须允许该连接方式。服务端要求 TLS 时，需要添加连接器并配置可信 CA。`kingbase-openssl` 依赖 OpenSSL，`kingbase-native-tls` 在 Linux 上也依赖 OpenSSL。

## 接入与部署

在应用的 `Cargo.toml` 中选择同步或异步驱动。应用的 `Cargo.lock` 记录实际使用的 Git 提交。

```toml
[dependencies]
kingbase = { git = "https://github.com/king-db/rust-kingbase.git" }
```

异步应用将依赖名改为 `tokio-kingbase`，并按应用需要配置 Tokio。采用源码交付时，可将依赖改为 `kingbase = { path = "../rust-kingbase/kingbase" }` 或 `tokio-kingbase = { path = "../rust-kingbase/tokio-kingbase" }`，路径相对于应用的 `Cargo.toml` 所在目录。添加 TLS 组件时，使用与驱动相同的 Git 提交或同一份本地源码。

驱动随应用一起编译。在应用目录执行 `cargo build --release`，提交应用的 `Cargo.lock` 后，后续交付构建可使用 `cargo build --release --locked`。部署时交付应用产物和所需的运行库。若应用动态链接 OpenSSL，运行环境也需要兼容的 OpenSSL 运行库。数据库地址、账号、密码和证书路径由应用在部署环境中配置。

## 连接与使用

### 连接字符串

以下同步和异步示例通过 `KINGBASE_URL` 读取配置。将示例里的账号、密码、主机和库名换成实际值。驱动省略端口时使用 `54321`，实例端口不同时请显式填写。生产凭据由应用的部署环境或密钥管理系统提供。

```sh
export KINGBASE_URL='kingbase://user:pwd@host:54321/dbname?sslmode=disable'
```

也可以用键值对形式，例如 `host=host port=54321 user=user password=pwd dbname=dbname sslmode=disable`。URL 中的密码如果含有 `@`、`:`、`/` 等保留字符，需要做百分号编码，例如 `@` 写成 `%40`。`sslmode=disable` 和 `NoTls` 只适用于明确允许明文连接的环境。

### 同步执行一条参数化查询

使用上面 `Cargo.toml` 中的 `kingbase` 依赖，把下面的代码放入 `src/main.rs`，执行 `cargo run`。连接成功后输出 `value = 42`。

```rust
use kingbase::{Client, NoTls};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let url = std::env::var("KINGBASE_URL")?;
    let mut client = Client::connect(&url, NoTls)?;
    let row = client.query_one("SELECT CAST($1 AS INT) AS value", &[&42_i32])?;
    let value: i32 = row.try_get(0)?;
    println!("value = {value}");
    client.close()?;
    Ok(())
}
```

### 异步执行同一条查询

异步应用使用以下依赖。

```toml
[dependencies]
tokio-kingbase = { git = "https://github.com/king-db/rust-kingbase.git" }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

`connect` 返回的 `Connection` 负责网络收发。把它交给 Tokio 任务后，`Client` 才能持续发送查询和接收结果。

```rust
use tokio_kingbase::NoTls;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let url = std::env::var("KINGBASE_URL")?;
    let (client, connection) = tokio_kingbase::connect(&url, NoTls).await?;
    let connection_task = tokio::spawn(connection);

    let row = client
        .query_one("SELECT CAST($1 AS INT) AS value", &[&42_i32])
        .await?;
    let value: i32 = row.try_get(0)?;
    println!("value = {value}");

    drop(client);
    connection_task.await??;
    Ok(())
}
```

### 通过 TLS 连接

以同步驱动和 `kingbase-openssl` 为例。在 `Cargo.toml` 中配置以下依赖，驱动与连接器使用同一份源码。

```toml
[dependencies]
kingbase = { git = "https://github.com/king-db/rust-kingbase.git" }
kingbase-openssl = { git = "https://github.com/king-db/rust-kingbase.git" }
openssl = "0.10"
```

主机名需与服务端证书匹配，CA 文件使用 PEM 格式。将下面的 Rust 代码保存为 `src/main.rs`，设置变量后运行 `cargo run`。

```sh
export KINGBASE_URL='kingbase://user:pwd@db.example.com:54321/dbname?sslmode=require'
export KINGBASE_CA_CERT='/path/to/kingbase-ca.pem'
```

```rust
use kingbase::Client;
use kingbase_openssl::MakeTlsConnector;
use openssl::ssl::{SslConnector, SslMethod};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let url = std::env::var("KINGBASE_URL")?;
    let ca = std::env::var("KINGBASE_CA_CERT")?;
    let mut tls = SslConnector::builder(SslMethod::tls())?;
    tls.set_ca_file(ca)?;

    let mut client = Client::connect(&url, MakeTlsConnector::new(tls.build()))?;
    let row = client.query_one("SELECT CAST($1 AS INT) AS value", &[&42_i32])?;
    let value: i32 = row.try_get(0)?;
    println!("value = {value}");
    client.close()?;
    Ok(())
}
```

`kcert` 和 `kcert_scram` 是独立的数据库认证方式。使用时在驱动依赖中开启 `with-kingbase-cert`，用 `kingbase_client_cert` 和 `kingbase_client_key` 指定客户端证书和私钥。也可只用 `kingbase_client_key` 指向含证书和私钥的 PKCS#12 文件。受密码保护的凭据通过 `kingbase_client_key_password` 解锁。`kcert_scram` 还需要数据库用户的 `password`。TLS 仍由连接器配置。

### 兼容模式与参数绑定

- 参数化 SQL 支持 `$1`、`$2` 等占位符。KingbaseES 的 MySQL、Oracle 和 SQL Server 兼容模式还分别支持 `?`、`:name` 和 `@name`。绑定顺序及存储过程用法见 `Client::prepare` 的说明。 [异步客户端 API](tokio-kingbase/src/client.rs)
- SQL Server 模式下，同一批次里先用作绑定参数的 `@name`，如果后面又用 `DECLARE` 声明同名局部变量，驱动会返回错误。局部变量名按不区分大小写匹配，绑定参数应使用不同名称。
- MySQL 兼容模式的 `sys.timestamp` 以 UTC 时刻传输。启用相应的日期时间功能后，可用 `chrono::DateTime`、`time::OffsetDateTime` 或 `jiff::Timestamp` 读写。服务端转成文本时仍按会话时区显示。

连接参数和 API 示例可查阅配置参考和上方的组件文档。 [同步连接配置](kingbase/src/config.rs) · [异步连接配置](tokio-kingbase/src/config.rs)

### 类型映射

- MySQL 模式整数绑定按目标类型校验范围。整数绑定到 `sys.bit` 时按最小位宽编码，零使用一位。列要求固定宽度时，用 `MySqlBit::from_u64(n, value)` 显式指定列宽。
- MySQL 模式的 `YEAR` 列用 `i32` 读写。驱动传输四字节整数，写入时由服务端校验年份范围。
- MySQL `MySqlTime` 使用有符号微秒表示持续时间。闰秒进位到下一分钟，进位后仍校验总范围。转换回 `chrono::NaiveTime` 只接受一天内的非负值。
- 在 Oracle 模式下，`chrono` 的带时区 `DateTime` 使用 UTC 的日期和时间分量绑定到 `DATE` 或 `TIME`。Oracle `DATE` 保留时分秒，精度为秒。`RAW(n)` 和 `VARBINARY` 可通过字节切片或 `Vec<u8>` 读写。
- 保留 `TimeTz`、`Interval`、`Money` 和 `MySqlJsonPath` 作为兼容 API。`TimeTz` 支持服务端的 `24:00:00` 边界。`Interval` 分别保留月、日和微秒。`Money` 按固定 100 倍单位解释整数，适用于两位小数尺度。`MySqlJsonPath` 的目标为 PG 兼容 `JSONPATH`。

## 测试与验证

### 一条命令跑全工作区的默认测试

以下命令运行整个工作区在默认功能下的单元测试、模拟协议测试、编译失败用例和文档测试。它无需启动数据库，也无需设置连接变量。依赖已缓存时，可给 Cargo 加 `--offline` 以禁止下载依赖。全工作区会编译 TLS 组件，需要上文列出的 OpenSSL 开发库。

```sh
cargo test --locked --workspace
```

以下是按需执行的离线检查。日常跑完上一条命令即可。修改某个模块或 feature 时，可用对应命令补充检查。

| 检查项 | 覆盖内容 | 命令 |
| --- | --- | --- |
| 关闭异步驱动默认功能 | 检查关闭默认 feature 后仍可工作的测试，包含无默认 Tokio 网络运行时的组合 | `cargo test --locked -p tokio-kingbase --no-default-features` |
| 开启异步驱动全部功能 | 检查可选类型映射和客户端证书认证等功能的编译及离线用例，需要 OpenSSL 开发库 | `cargo test --locked -p tokio-kingbase --all-features` |
| `startup_compat` | 模拟服务端启动消息，验证模式探测、类型查询及预编译语句清理 | `cargo test --locked -p tokio-kingbase --test startup_compat` |
| `placeholder_compat` | 验证各兼容模式的 SQL 词法、占位符和改写规则 | `cargo test --locked -p tokio-kingbase --test placeholder_compat` |
| `mac_auth`、`kcert_auth` | 协议层的 MAC 与证书认证报文回归测试 | `cargo test --locked -p kingbase-protocol --test mac_auth --test kcert_auth` |
| `type_boundaries` | 检查日期时间、数值等类型的边界及编解码 | `cargo test --locked -p kingbase-types --all-features --test type_boundaries` |

### KingbaseES 联库测试

联库用例带有 `#[ignore]`，按下表的测试组配置变量后，通过 `-- --ignored` 运行。表里的必填项只针对该行。请使用专用测试库，部分用例会创建表、类型或存储过程。通用和模式专项用例使用 `NoTls`，测试库需允许明文连接。连接变量支持 URL 或上面的键值对写法。

例如，跑通用 SQL 用例前可以配置 `KINGBASE_TEST_URL`，跑 Oracle 专项前可以配置 `KINGBASE_ORACLE_URL`。这里的账号、密码、主机及库名都是占位值。

```sh
export KINGBASE_TEST_URL='kingbase://user:pwd@pg-host:54321/test_db?sslmode=disable'
export KINGBASE_ORACLE_URL='kingbase://user:pwd@oracle-host:54321/test_db?sslmode=disable'
```

#### 通用 SQL、兼容模式和扩展

| 测试组 | 覆盖内容 | 必填变量 | 前置条件或可选项 | 命令 |
| --- | --- | --- | --- | --- |
| 同步通用 SQL | 查询、事务、预编译和批量操作 | `KINGBASE_TEST_URL` | 建议使用 KES PG 模式 | `cargo test --locked -p kingbase --lib -- --ignored` |
| 类型派生宏 | 枚举、域、复合类型和透明包装类型 | `KINGBASE_TEST_URL` | 建议使用 KES PG 模式，账号应能在测试库创建类型 | `cargo test --locked -p kingbase-derive-test -- --ignored` |
| 异步通用 SQL | 参数、事务、类型和二进制 COPY | `KINGBASE_TEST_URL` | 使用 KES PG 模式，URL 指定一个 TCP 主机。扩展、认证和 Unix 套接字按相应测试组单独运行 | `cargo test --locked -p tokio-kingbase --all-features --test test -- --ignored --skip extension_ --skip unix_socket --skip authentication::` |
| `pg_live_` | PG 模式的参数和查询兼容性 | `KINGBASE_PG_URL` | 使用 KES PG 模式或 PostgreSQL | `cargo test --locked -p tokio-kingbase --all-features --test placeholder_compat pg_live_ -- --ignored` |
| `oracle_live_` | Oracle 占位符、`CALL`、包过程和数据类型 | `KINGBASE_ORACLE_URL` | 使用 Oracle 模式。全组需要支持 `enable_backquote`，账号应能创建 schema 和包，并可设置 `enable_unpaired_comment` | `cargo test --locked -p tokio-kingbase --all-features --test placeholder_compat oracle_live_ -- --ignored` |
| `mysql_live_` | MySQL 占位符、SQL 模式和数据类型 | `KINGBASE_MYSQL_URL` | 使用 MySQL 模式。全组要求账号可设置 `enable_unpaired_comment` | `cargo test --locked -p tokio-kingbase --all-features --test placeholder_compat mysql_live_ -- --ignored` |
| `sqlserver_live_` | SQL Server 占位符、命名 `EXEC`、控制流和数据类型 | `KINGBASE_SQLSERVER_URL` | 使用 SQL Server 模式，账号应能创建测试过程或临时对象 | `cargo test --locked -p tokio-kingbase --all-features --test placeholder_compat sqlserver_live_ -- --ignored` |
| `extension_` | `hstore`、`citext`、`ltree` 类型及其相关用例 | `KINGBASE_TEST_URL` | 按需在测试库安装扩展，例如 `CREATE EXTENSION IF NOT EXISTS hstore`。`ltree` 用例需要 `ltree`、`lquery`、`ltxtquery` 提供二进制收发。可将 `extension_` 改为 `extension_hstore` 等筛选已安装的扩展 | `cargo test --locked -p tokio-kingbase --all-features --test test extension_ -- --ignored` |
| `unix_socket` | Unix 套接字连接与查询 | `KINGBASE_TEST_SOCKET_URL` | 仅 Unix 平台。用 `host=/实际套接字目录 port=54321 user=user dbname=test_db` 形式配置，按实例补充认证参数 | `cargo test --locked -p tokio-kingbase --test test unix_socket -- --ignored` |

#### TLS 与密码认证

两种 TLS 实现共用测试配置。`KINGBASE_TEST_CA_CERT` 设为签发测试服务端证书的 CA 的 PEM 文件路径。TLS 测试 URL 使用一个与证书匹配的 TCP 主机名，例如 `kingbase://user:pwd@db.example.com:54321/test_db?sslmode=require`。成功连接的用例通过 `pg_catalog.pg_stat_ssl` 验证连接已加密。

| 测试组 | 覆盖内容 | 必填变量 | 前置条件 | 命令 |
| --- | --- | --- | --- | --- |
| 常规 TLS | `require`、`prefer` 及同步、异步客户端连接 | `KINGBASE_TEST_TLS_URL`、`KINGBASE_TEST_CA_CERT` | 支持常规 TLS 协商 | `cargo test --locked -p kingbase-native-tls -p kingbase-openssl -- --ignored --exact test::raw_tls_require test::raw_tls_prefer test::sync_tls test::async_tls` |
| TLS 直连 | 直接 TLS 握手 | `KINGBASE_TEST_TLS_DIRECT_URL`、`KINGBASE_TEST_CA_CERT` | 需要支持直连和 `postgresql` ALPN | `cargo test --locked -p kingbase-native-tls -p kingbase-openssl -- --ignored --exact test::raw_tls_direct` |
| TLS + SCRAM | TLS 连接上的 SCRAM 登录 | `KINGBASE_TEST_TLS_SCRAM_URL`、`KINGBASE_TEST_CA_CERT` | 测试账号使用 SCRAM | `cargo test --locked -p kingbase-native-tls -p kingbase-openssl -- --ignored --exact test::raw_tls_scram` |
| TLS + 通道绑定 | 要求通道绑定时的登录 | `KINGBASE_TEST_TLS_SCRAM_URL`、`KINGBASE_TEST_CA_CERT` | 实例须支持 `SCRAM-SHA-256-PLUS` | `cargo test --locked -p kingbase-native-tls -p kingbase-openssl -- --ignored --exact test::raw_tls_requires_channel_binding` |
| TLS 拒绝缺少通道绑定 | 要求通道绑定时，缺少该能力的认证方式应返回错误 | `KINGBASE_TEST_TLS_PASSWORD_URL`、`KINGBASE_TEST_CA_CERT` | 测试账号可通过 TLS 登录，但认证方式不提供通道绑定 | `cargo test --locked -p kingbase-native-tls -p kingbase-openssl -- --ignored --exact test::raw_tls_rejects_missing_channel_binding` |
| 普通密码 | 核对正确、缺失和错误密码的结果 | `KINGBASE_TEST_PASSWORD_URL` | TCP 连接，服务端为该账号配置普通密码认证，URL 必须带密码 | `cargo test --locked -p tokio-kingbase --test test authentication::password_login -- --ignored` |
| MD5 | 核对正确、缺失和错误密码的结果 | `KINGBASE_TEST_MD5_URL` | TCP 连接，服务端为该账号配置 MD5 认证，URL 必须带密码 | `cargo test --locked -p tokio-kingbase --test test authentication::md5_login -- --ignored` |
| SCRAM | 核对正确、缺失和错误密码的结果 | `KINGBASE_TEST_SCRAM_URL` | TCP 连接，服务端为该账号配置 SCRAM 认证，URL 必须带密码 | `cargo test --locked -p tokio-kingbase --test test authentication::scram_login -- --ignored` |

所有适用于当前平台的联库测试，可以在所需变量、扩展和服务端能力都准备齐全后用一条命令执行。只有部分环境时，直接选对应的表格行运行。

```sh
cargo test --locked --workspace --all-features -- --ignored
```

性能基准单独运行。两个 Criterion 基准使用 `KINGBASE_TEST_URL`，配置后用 `cargo bench --locked -p kingbase -p tokio-kingbase --bench bench` 执行。

### 发布包检查

```sh
cargo package --locked --workspace --exclude codegen --exclude kingbase-derive-test --list
```

## 许可证与上游来源

本项目采用 MIT 或 Apache-2.0 双许可证。 [MIT 许可证](LICENSE-MIT) · [Apache-2.0 许可证](LICENSE-APACHE) · [第三方声明](THIRD_PARTY)
