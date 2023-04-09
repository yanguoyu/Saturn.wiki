- capacity 表示 cell 的总空间大小，单位为 byte，代码最多存储内容
     从下面这张图可以看出，这个 cell 最多可以存储 215 bytes，目前使用了 204 bytes.
<img width="1448" alt="image" src="https://user-images.githubusercontent.com/12881040/230780336-398aabe4-6614-4bdd-a442-f0f89258b3cf.png">

- lock
   - code_hash 一段代码的 hash
   - args 代码执行时传入的参数
   - hash_type 确定查找 code_hash 的方式，查找根据 hash_type 和 code_hash 在 cell_dep 中进行查找
   // todo 查找方式，如何根据 hash_type 和 code_hash 查找到对应的二进制代码

- type 结构与 lock 类似，主要用于添加一些其他的验证逻辑，与 `lock` 不同的是，在交易验证时，lock 脚本只有 inputs 会执行，type 脚本则是 inputs 和 outputs 都会执行

- data 可以存储任意数据，有时会存储二进制代码