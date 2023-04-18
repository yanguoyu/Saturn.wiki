- capacity 表示 cell 的总空间大小，单位为 byte，代码最多存储内容
     从下面这张图可以看出，这个 cell 最多可以存储 215 bytes，目前使用了 204 bytes.
<img width="1448" alt="image" src="https://user-images.githubusercontent.com/12881040/230780336-398aabe4-6614-4bdd-a442-f0f89258b3cf.png">

- lock
   - code_hash 一段代码的 hash
   - args 代码执行时传入的参数
   - hash_type 确定查找 code_hash 的方式，查找根据 hash_type 和 code_hash 在 cell_dep 中进行查找
    1. 如果 hash_type 是 data, 则取 cell_dep 中 data 的 hash 为 code_hash 的对应 cell
    2. 如果 hash_type 是 type, 则取 cell_dep 中 type 的 hash 为 code_hash 的对应 cell
   需要注意的是，如果 cell_dep 中的 dep_type 为 dep_group 时，需要把 dep_group 里面的 cell 进行展开。dep_group 的 cell 里面的 data 存储了需要展开的 Outpoint. 比如展开 https://explorer.nervos.org/scripts#secp256k1_blake160 secp256，data 为 `0x02000000e2fb199810d49a4d8beec56718ba2593b665db9d52299a0f9e6e75416d73ff5c03000000e2fb199810d49a4d8beec56718ba2593b665db9d52299a0f9e6e75416d73ff5c01000000 `. 这个存储的方式使用的是 https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0008-serialization/0008-serialization.md#molecule， 存储的数据结构为 `{tx_hash: Uint256BE, index: Uint32LE }[]`。我们可以使用 https://github.com/ckb-js/lumos/tree/develop/packages/codec 进行展开。
```typescript
const { molecule, number } = require('@ckb-lumos/codec')

const group = molecule.vector(molecule.struct({
  tx_hash: number.Uint256LE,
  index: number.Uint32LE,
}, ['tx_hash', 'index']))

const unpackRes = group.unpack("0x02000000e2fb199810d49a4d8beec56718ba2593b665db9d52299a0f9e6e75416d73ff5c03000000e2fb199810d49a4d8beec56718ba2593b665db9d52299a0f9e6e75416d73ff5c01000000")

console.log(unpackRes.map(v => ({ tx_hash: v.tx_hash.toHexString(), index: v.index })))

/*
[
  {
    tx_hash: '0xe2fb199810d49a4d8beec56718ba2593b665db9d52299a0f9e6e75416d73ff5c',
    index: 3
  },
  {
    tx_hash: '0xe2fb199810d49a4d8beec56718ba2593b665db9d52299a0f9e6e75416d73ff5c',
    index: 1
  }
]
*/
```
根据这个 tx_hash, 找到交易 https://explorer.nervos.org/transaction/0xe2fb199810d49a4d8beec56718ba2593b665db9d52299a0f9e6e75416d73ff5c.
计算 typeScript hash. 第二个的 `dep_type ` 为 `code`。
<img width="1480" alt="image" src="https://user-images.githubusercontent.com/12881040/230819126-c2137c73-67e2-4b19-bd9a-b0af0c74544d.png">

```javascript
const { blockchain, utils } = require('@ckb-lumos/base')

const script = blockchain.Script.pack({
  "codeHash": '0x00000000000000000000000000000000000000000000000000545950455f4944',
  "hashType": 'type',
  "args": '0x8536c9d5d908bd89fc70099e4284870708b6632356aad98734fcf43f6f71c304'
})
console.log(new utils.CKBHasher().update(script).digestHex()) // 0x9bd7e06f3ecf4be0f2fcd2188b23f1b9fcc88e5d4b65a8637b17723bbda3cce8
```
`0x9bd7e06f3ecf4be0f2fcd2188b23f1b9fcc88e5d4b65a8637b17723bbda3cce8` 匹配上了即找到了对应的 cell.

- type 结构与 lock 类似，主要用于添加一些其他的验证逻辑，与 `lock` 不同的是，在交易验证时，lock 脚本只有 inputs 会执行，type 脚本则是 inputs 和 outputs 都会执行

- data 可以存储任意数据，有时会存储二进制代码，比如 code_hash 为 `data`, `data1` 时。