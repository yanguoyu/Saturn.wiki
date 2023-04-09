## Transaction 
一笔 Transaction 包含以下字段：
- version
- cell_deps
- header_deps
- inputs
- outputs
- outputs_data
- witnesses

### version 
```
{
    "version": "0x0",
    ...,
}   
```
version (currently must be 0)，当前版本必须为 0，原有的语义是用于分叉

实际就是 tx 的结构有不同的版本，常用于分叉


### cell_deps
```
{
  ...,
  "cell_deps": [
    {
      "out_point": {
        "tx_hash": "0xbd864a269201d7052d4eb3f753f49f7c68b8edc386afc8bb6ef3e15a05facca2",
        "index": "0x0"
      },
      "dep_type": "dep_group"
    }
  ],
  ...,
}
```

一个 outpoint 数组，指向此 Tracsaction 依赖的 cells。 只有 `live` 的 cells 才可以列在这里。这里列出的 cells 是 `read-only` 的。

cell_deps 中的 outpoint 包含 tx_hash 和 index，组合起来可以找到对应的 output cell



`dep_type 的含义:`
dep_type
    - dep_group
    - code
    
如果是 code 就代表这个 outpoint 对应的 cell 的 data 就是合约 binary
如果是 dep_group 的话就代表 outpoint 对应的 cell 的 data 是一个 OutPoint 数组，解析之后的 out points 对应的 cells 的 data 拼起来是合约 binary

cell_deps 中的 cell 一般用于储存数据，这个数据一般用于 ckb-vm 的可执行代码，亦或者是合约中可以利用的只读数据

### header_deps
```
{
  ...,
  "header_deps": [
    "0xaa1124da6a230435298d83a12dd6c13f7d58caf7853f39cea8aad992ef88a422"
  ],
  ...,
}
```

用于存放 block_hash, 并可以在合约中 load 这个 block 的数据
根据 rfc
```
There are two ways to load a header in a script using syscall ckb_load_header:

 - Via header deps index.
 - Via an input or a cell dep. The syscall will return the block in which the cell is created if that block is listed in header_deps.
```

有两种方式索引
1. 直接在 header_deps 中指定 block_hash
2. header_deps 指定 inputs 或 cell_deps 中 cell 所产生的 block_hash


### inputs 和 outputs
input 和 output 实际都是 cell, tx 为 input 和 output 的状态转换提供了机会

#### input
```
  ...,
  "inputs": [
    {
      "previous_output": {
        "tx_hash": "0x8389eba3ae414fb6a3019aa47583e9be36d096c55ab2e00ec49bdb012c24844d",
        "index": "0x1"
      },
      "since": "0x0"
    }
  ],
  ...,
```

input 实际也是一个 cell，在 tx 中表现为 outpoint(引用)
outpoint 中存在一个字段 since

详情参考 [RPC 17](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0017-tx-valid-since/0017-tx-valid-since.md)


#### output
```
{
  ...,
  "outputs": [
    {
      "capacity": "0x1996822511",
      "lock": {
        "code_hash": "0x9bd7e06f3ecf4be0f2fcd2188b23f1b9fcc88e5d4b65a8637b17723bbda3cce8",
        "args": "0x2ec3a5fb4098b14f4887555fe58d966cab2c6a63",
        "hash_type": "type"
      },
      "type": null
    }
  ],  
  ...,
}
```


### outputs_data
```
{
  ...,
  "outputs": [
    cell_1,
    cell_2
  ],  
  "outputs_data": [
    "0x",
    "0x"
  ],
  ...,
}
```
用于存放 cell 的 data，也就是存放 cell 所拥有的数据

outputs 和 outputs_data 在 tx 中都是数组，通过 index 索引
outputs[0] => outputs_data[0] 

### witnesses



lock grouy

todo Anyone-can-pay 签名
todo cheque cell 签名
todo secp256k1 cell 签名
todo pw-lock cell 签名
todo omnilock cell 签名

todo 数据存放








### tx 交易费用的计算
todo


### tx Outputs Validator



