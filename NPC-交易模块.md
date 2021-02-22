# 介绍
NPC 交易模块需要 Citizens 插件的支持，使得右击 NPC 可以打开交易面板，支持包括插件生成的物品在内的交易。

# 相关指令
用法：`/trade <NpcID> <create|delete|edit|set|remove> [slot] [value]`

权限：`trade.admin`

说明：使用 `/npc sel` 对着 NPC 可以得到它的 ID，之后可以用在本命令中；

* `create` 参数表示创建新的交易面板

* `delete` 参数表示删除交易面板，不可恢复

* `edit` 参数可以打开交易面板进行编辑，可以直接将物品放入，关闭后即完成保存

* `set` 参数可以根据指定的 slot 进行交易项的指定，交易项包含 buy 和 sell 两种类型

* `remove` 参数可以根据指定的 slot 进行交易项的删除，不可恢复

具体请看示例。

示例：

/trade 5 create 铁匠铺 --- 表示给 ID 为 5 的 NPC 创建名为铁匠铺的交易面板

/trade 5 delete --- 表示删除 ID 为 5 的 NPC 的交易面板

/trade 5 edit --- 表示打开 ID 为 5 的 NPC 的交易面板

/trade 5 set 21 buy 500 --- 表示 ID 为 5 的 NPC 的交易面板的第 21 项的交易类型设置为购买，价格为 500

/trade 5 set 40 sell 800 --- 表示 ID 为 5 的 NPC 的交易面板的第 40 项的交易类型设置为出售，价格为 800

/trade 5 remove 32 --- 表示移除 ID 为 5 的 NPC 的交易面板的第 32 项交易项

※ 交易项从 0 开始编号