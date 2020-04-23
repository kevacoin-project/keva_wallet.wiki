# 如何将桌面钱包地址导出到手机钱包

1. 找出您要从台式机钱包转移到移动钱包的地址。 例如。 VD4VpLfMm55nRvtyrZ3qmYuhenneSAZxYd。

2. 在桌面钱包上，单击“帮助->调试窗口”。 输入命令：

```
dumpprivkey VD4VpLfMm55nRvtyrZ3qmYuhenneSAZxYd
```
VD4VpLfMm55nRvtyrZ3qmYuhenneSAZxYd只是一个示例。 您应该使用您的实际地址。

3. 复制以上命令的输出，即私钥。

4. 在移动钱包上，创建一个新的钱包。 在“添加钱包”屏幕上，点击“导入钱包”。

5. 将私钥粘贴在文本字段上，然后点击“导入”。

如果正确执行上述步骤，将创建一个紫色的单一地址钱包。