# SM2 椭圆曲线公钥密码算法实现

本项目实现了中国国家密码管理局发布的SM2椭圆曲线公钥密码算法，包括数字签名和加密解密两大核心功能。项目提供了Java（桌面端和Android端）和C++多种实现方式。

## 项目背景

SM2是中国自主设计的椭圆曲线公钥密码算法，于2010年被正式发布为国家标准（GB/T 32918系列）。与RSA算法相比，SM2具有更短的密钥长度和更高的安全性。本项目严格遵循SM2算法标准规范文档实现。

## 功能特性

### 核心功能
- **SM2数字签名**：支持消息签名和签名验证，包含完整的用户标识处理
- **SM2加密解密**：支持使用公钥加密、私钥解密的对称加密模式
- **SM3哈希算法**：集成国家密码管理局发布的SM3密码杂凑算法

### 多平台支持
- Java桌面应用（Maven项目）
- Android移动应用
- C++版本（基于MIRACL大数库）

## 项目结构

```
SM2/
├── 代码/
│   ├── JAVA/
│   │   ├── SM2_ENCRY/           # Java加密解密实现
│   │   │   ├── src/main/java/org/example/
│   │   │   │   ├── SM2.java     # 加密解密核心算法
│   │   │   │   ├── SM3.java     # SM3哈希算法
│   │   │   │   └── Main.java    # 测试入口
│   │   │   └── pom.xml          # Maven配置
│   │   ├── SM2_SIGN/            # Java签名验签实现
│   │   │   ├── src/main/java/org/example/
│   │   │   │   ├── SM2.java     # 签名验签核心算法
│   │   │   │   ├── SM3.java     # SM3哈希算法
│   │   │   │   └── Main.java    # 测试入口
│   │   │   └── pom.xml          # Maven配置
│   │   └── SM2_test/            # Android演示应用
│   │       └── app/src/main/java/com/example/sm2_test/
│   │           ├── MainActivity.java
│   │           ├── SM2SIGN.java
│   │           ├── SM2ENCRY.java
│   │           └── SM3.java
│   └── C++/
│       └── SM2_sign-pul-master/ # C++完整实现
│           ├── SM2_sign.c       # 签名验签实现
│           ├── SM2_sign.h       # 头文件
│           ├── test_SM2_sign.c  # 测试代码
│           └── miracl.h         # MIRACL大数库头文件
├── 文档/
│   ├── SM2 中文/                 # SM2标准文档（中文）
│   │   ├── SM2椭圆曲线公钥密码算法第1部分：总则.pdf
│   │   ├── SM2椭圆曲线公钥密码算法第2部分：数字签名算法.pdf
│   │   ├── SM2椭圆曲线公钥密码算法第3部分：密钥交换协议.pdf
│   │   ├── SM2椭圆曲线公钥密码算法第4部分：公钥加密算法.pdf
│   │   └── SM2椭圆曲线公钥密码算法第5部分：参数定义.pdf
│   └── 测试结果/
│       ├── 签名验签时间测试结果.txt
│       └── 加密解密时间测试结果.txt
└── README.md
```

## 算法参数

本实现使用SM2标准推荐的256位椭圆曲线参数：

| 参数 | 值 |
|------|-----|
| 素数p | FFFFFFFE FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF 00000000 FFFFFFFF FFFFFFFF |
| 系数a | FFFFFFFE FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF 00000000 FFFFFFFF FFFFFFFC |
| 系数b | 28E9FA9E 9D9F5E34 4D5A9E4B CF6509A7 F39789F5 15AB8F92 DDBCBD41 4D940E93 |
| 基点G的x坐标 | 32C4AE2C 1F198119 5F990446 6A39C994 8FE30BBF F2660BE1 715A4589 334C74C7 |
| 基点G的y坐标 | BC3736A2 F4F6779C 59BDCEE3 6B692153 D0A9877C C62A4740 02DF32E5 2139F0A0 |
| 阶n | FFFFFFFE FFFFFFFF FFFFFFFF FFFFFFFF 7203DF6B 21C6052B 53BBF409 39D54123 |

## 快速开始

### Java桌面版本

#### 签名验签示例

```java
import org.example.SM2;
import org.example.SM2.SM2KeyPair;
import org.example.SM2.Signature;

SM2 sm2 = new SM2();
sm2.generateKeyPair();
SM2KeyPair keyPair = sm2.keyPair;

String IDA = "1234567812345678";
String message = "message digest";

Signature signature = sm2.sign(message, IDA, keyPair);
boolean result = sm2.verify(message, signature, IDA, keyPair.getPublicKey());
```

#### 加密解密示例

```java
import org.example.SM2;
import org.example.SM2.SM2KeyPair;

SM2 sm2 = new SM2();
sm2.generateKeyPair();
SM2KeyPair keyPair = sm2.keyPair;

String plaintext = "Hello SM2";
byte[] ciphertext = sm2.encrypt(plaintext, keyPair.getPublicKey());
String decrypted = sm2.decrypt(ciphertext, keyPair.getPrivateKey());
```

#### 编译运行

```bash
cd 代码/JAVA/SM2_SIGN
mvn compile
mvn exec:java -Dexec.mainClass="org.example.Main"

cd 代码/JAVA/SM2_ENCRY
mvn compile
mvn exec:java -Dexec.mainClass="org.example.Main"
```

### Android应用

详见 `代码/JAVA/SM2_test/README.md`，主要步骤：

1. 使用Android Studio打开 `代码/JAVA/SM2_test` 目录
2. 连接Android设备或启动模拟器
3. 构建并运行应用

### C++版本

```bash
cd 代码/C++/SM2_sign-pul-master
# 使用Visual Studio打开SM2_sign-pul.sln
# 编译并运行
```

## 性能测试

### 签名验签性能

基于1000次测试的平均结果：

| 指标 | 平均耗时 |
|------|----------|
| 签名时间 | 6.08 ms |
| 验签时间 | 6.48 ms |

### 加密解密性能

详细测试数据请参阅 `文档/测试结果/加密解密时间测试结果.txt`

## 技术实现

### Java实现依赖

- **BouncyCastle** (bcprov-jdk15on 1.70)：提供了椭圆曲线数学运算和密钥管理功能
- **JUnit** (3.8.1)：单元测试框架

### C++实现依赖

- **MIRACL**：高精度大数运算库

### 核心算法流程

#### 签名算法（基于GB/T 32918.2）

1. 计算用户标识字节数组ZA = SM3(ENTLA || IDA || a || b || xG || yG || xA || yA)
2. 计算M' = ZA || M
3. 计算e = SM3(M')
4. 产生随机数k ∈ [1, n-1]
5. 计算点(x1, y1) = [k]G
6. 计算r = (e + x1) mod n
7. 若r=0或r+k=n，则返回步骤4
8. 计算s = (d+1)^(-1) · (k - r·d) mod n
9. 若s=0，则返回步骤4
10. 返回签名(r, s)

#### 验签算法

1. 验证r ∈ [1, n-1]
2. 验证s ∈ [1, n-1]
3. 计算ZA和M' = ZA || M
4. 计算e = SM3(M')
5. 计算t = (r + s) mod n
6. 若t=0，则验证失败
7. 计算(x1, y1) = [s]G + [t]PA
8. 计算R = (e + x1) mod n
9. 验证R = r

#### 加密算法（基于GB/T 32918.4）

1. 用随机数发生器产生随机数k ∈ [1, n-1]
2. 计算椭圆曲线点C1 = [k]G = (x1, y1)
3. 计算椭圆曲线点S = [h]PB
4. 验证S ≠ 无穷远点
5. 计算[dB]PB = (x2, y2)
6. 计算t = KDF(x2 || y2, klen)
7. 若t为全零，则返回步骤1
8. 计算C2 = M ⊕ t
9. 计算C3 = SM3(x2 || M || y2)
10. 输出密文C = C1 || C3 || C2

## 开发说明

### 代码规范
- 严格遵循《SM2椭圆曲线公钥密码算法》国家标准
- 所有参数均使用标准推荐值
- 关键算法实现包含详细注释

### 注意事项
- 生产环境中请使用安全的随机数生成器
- 私钥必须妥善保管，切勿泄露
- 本实现仅供学习和研究使用

## 相关文档

- [SM2标准文档 - 第1部分：总则](文档/SM2%20中文/SM2椭圆曲线公钥密码算法第1部分%20总则.pdf)
- [SM2标准文档 - 第2部分：数字签名算法](文档/SM2%20中文/SM2椭圆曲线公钥密码算法第2部分%20数字签名算法.pdf)
- [SM2标准文档 - 第4部分：公钥加密算法](文档/SM2%20中文/SM2椭圆曲线公钥密码算法第4部分%20公钥加密算法.pdf)
- [SM2标准文档 - 第5部分：参数定义](文档/SM2%20中文/SM2椭圆曲线公钥密码算法第5部分%20参数定义.pdf)

## 许可证

本项目仅供学习研究使用，不承担任何使用责任。

## 作者

rainInk
