# 错误注入项目文档

### 1. AES128 Decrypt:

#### 1.1 功能说明

分析AES 128错误注入的数据，恢复密钥。

```
aes128decrypt.exe datafile_path [-o output_path]
```

- ***datafile_path*** ：指定数据文件的路径，数据文件可包含若干行，每行数据由明文、正确密文、错误注入密文的十六进制表示，例如：
  ```
  00112233445566778899aabbccddeeff 69c4e0d86a7b0430d8cdb78070b4c55a 6efb4ac7cbec2af3913878ef0bc68653 
  ```

- ***output_path***：可选项，指定密钥的输出路径，不设置时，默认输出到标准输出，获得的密钥以十六进制表示，例如：
 ```
  00112233445566778899aabbccddeeff 
 ```

#### 1.2 数据结构
```cpp
  struct FaultPair {
     uint8_t plain[16];        // 明文
     uint8_t cipher[16];       // 正确密文
     uint8_t faultcipher[16];  // 错误密文
}
```
```cpp
  struct DDTNode {
	int count;           // 解的个数
	uint8_t input[4];    // 解
};
```

#### 1.3 函数说明

```cpp
class AESFaultAnalysis   // AES128错误注入分析类
{
  public:
       ...
       AESFaultAnalysis(CipherSpace *); // 设置数据空间
       void Decrypt();                  // 获取密钥
       const KeySpace & GetKeys();      // 返回密钥
   private:
       void calculateDDT();             // 计算AES的DDT表
       void DecryptOnePair();           // 通过一组数据获取密钥
       void DecryptPairs();             // 通过多组数据获取密钥
   private:
       CipherSpace *pCipher; // 数据空间
       KeySpace *keys;       // 密钥
       DDTNode *DDT;         // DDT表指针
}
```

### 2. DES Decrypt

#### 2.1 功能说明

分析DES错误注入的结果，得到最后一轮的轮密钥。

```
desdecrypt.exe datafile_path [ -o output_path ]
```

- ***datafile_path***：des错误注入数据文件的路径，数据文件可包含若干行数据，每行数据由明文、正确密文、错误注入密文的十六进制表示，例如：

  ```
  f5b91a83699aca72 cf515bacd16d7b70 cf415fa8c36d7b70
  ```


- ***output_path***：可选项，指定密钥的输出路径 ，不设置时，默认输出到标准输出，获得的密钥以十六进制表示，例如：
  ```
  last round subkey: 291e82a34380
  ```

#### 2.2 数据结构

```cpp
struct DESFaultPair {
	uint64_t plain;          // 明文
	uint64_t cipher;         // 正确密文
	uint64_t faultcipher;    // 错误注入密文
};

typedef vector<DESFaultPair> DESCipherSpace; // DES错误注入数据空间
```
#### 2.3 函数说明
```cpp
class DESFaultAnalysis          // DES错误注入分析类
{
  public:
       ...
       DESFaultAnalysis(DESCipherSpace *); // 设置数据空间
       void Decrypt();          // 获取密钥
   private:
       CipherSpace *pDESCipher; // 数据空间
}
```

## 3. SM4 Decrypt

#### 3.1 功能说明

分析SM4错误注入数据，恢复密钥。


```shell
sm4decrypt.exe datafile_path [ -o output_path ]
```

- ***datafile_path*** ：sm4错误注入数据文件的路径，数据文件可包含若干行数据，每行数据由明文、正确密文、错误密文的十六进制表示，例如：

  ```
  929b68773f1d690086cd232ba47de9c7 cdd322d612ed8eddb68347509763873b 880bf878e2d38c23ea3579ad812680ab
  ```


- ***output_path***：可选项，指定密钥的输出路径 ，不设置时，默认输出到标准输出，获得的密钥以十六进制表示，例如：

  ```
  0123456789abcdeffedcba9876543210
  ```

#### 3.2 数据结构
```cpp
struct DDTNode {
	int count;       // 解的数目
	uint8_t val[4];  // 解
};
```

```cpp
struct FaultCipherPair {
	unsigned char msg[16];            // sm4明文
	unsigned char ciphertext[16];     // sm4密文
	unsigned char faultcipher[16];    // sm4错误注入密文
};

typedef vector<FaultCipherPair> SM4CipherSpace; // sm4错误注入数据空间
```


#### 3.3 函数说明

```cpp
class SM4FaultAnalysis   // SM4错误注入分析
{
public:
    ...
	SM4FaultAnalysis(unsigned char cipher[], unsigned char faultCipher[], unsigned char message[]);       // 初始化明文、密文和错误注入密文
	void buildDDT();                           // 创建DDT表
	void RetriveKey(uint32_t rk31, uint32_t rk30, uint32_t rk29, uint32_t rk28, unsigned char key[]);          // 根据最后一轮密钥获得初始密钥
	void Decrypt();                           // 获取密钥函数
private:
	unsigned char cipher[16];         // 正确密文 
	unsigned char faultCipher[16];    // 错误注入密文
	unsigned char message[16];        // 明文
	DDTNode *ddt=NULL;                // DDT表指针
};
```

