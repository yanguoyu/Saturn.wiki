Block 中包含这些字段
- uncles
- transactions
- proposals
- header

## transactions

```
{
    "transactions": [
        {...},
        ...
    ]
}
```

transactions 存储了当前区块中的所有交易，具体交易的结构详见 tx

## uncles

```
{
    "uncles": [
        {
            headers: {...},
            proposals: [
                "0xa0ef4eb5f4ceeb08a4c8",
                ...
            ]
        }
    ],
    ...,
}
```

## proposals

```
{
    "proposals": [
        "0xa0ef4eb5f4ceeb08a4c8",
        ...
    ]
}
```

## header

header 中包含这些字段
- version
- compact_target
- timestamp
- number
- epoch
- parent_hash
- transactions_root
- proposals_hash
- uncles_hash
- dao

### version

```
{
    "version": "0x0",
    ...,
}
```

version (currently must be 0)，当前版本必须为 0，原有的语义是用于分叉

与 tx 相同，实际就是 header 的结构有不同的版本，常用于分叉

