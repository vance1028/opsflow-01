# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA，再应用仓库内的可信测试补丁；不要在当前修复结果源码上期待重新出现修复前失败。

## 问题现象

备件领料单生成的结果不对，麻烦帮我修一下。

一条巡检路线（route）会一次服务多个工单。仓库按路线生成领料单：每张领料单先放这条路线共用的耗材（手套、胶带这类），后面接这张单子对应工单自己要用的备件。现在拿到的结果明显串了：

- 一条路线三个工单，分别要 P-AAA、P-BBB 加 P-CCC、P-DDD。生成出来的三张单子里，前两张单子的工单专属备件都变成了最后那个工单的 P-DDD；
- 第二张单子行数看着是对的（4 行），内容却是共用耗材 + P-DDD + P-CCC，本该出现的 P-BBB 不见了；
- 合计件数跟着错，第一张应该 5 件，实际报 6 件；
- 只有排在最后那个工单的单子是对的；路线只有一个工单时结果完全正常。

仓库同事还发现另一个现象：拿到返回结果后改其中一张单子的耗材数量，另一张单子同一行的数量也跟着变了。

复现：给一个站点建三个工单，各自挂上不同的备件行，然后按这条路线生成领料单（HTTP 走 POST /api/routes/picklists，命令行走 opsflow picklist -orders ...），逐张对比内容。

期望行为：
- 每张领料单 = 这条路线的共用耗材（按 SKU 升序、重复 SKU 已合并）+ 且仅 + 这张单子对应工单的备件行；
- 各张领料单彼此独立，改动其中一张返回结果不会影响其他任何一张；
- 路线没有共用耗材时，单子里只有该工单自己的备件行；
- 合计件数等于单子上各行数量之和。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/opsflow-01
- 仓库地址：https://github.com/vance1028/opsflow-01.git
- parent SHA：13bdec1931188f035572fe6f3d57f1242afa1b20

## 复现步骤

```bash
git clone -- https://github.com/vance1028/opsflow-01.git bug-repro
cd bug-repro
git checkout --detach 13bdec1931188f035572fe6f3d57f1242afa1b20
git apply ../BENZHI_VALIDATION/trusted-test.patch
go test ./internal/inventory/ -run "TestRoutePickListsAreIndependent|TestRoutePickListsMutationDoesNotLeak|TestRoutePickListsWithoutStagingLines|TestRoutePickListsWithSingleOrder" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/inventory/ -run "TestRoutePickListsAreIndependent|TestRoutePickListsMutationDoesNotLeak|TestRoutePickListsWithoutStagingLines|TestRoutePickListsWithSingleOrder" -count=1 -v
=== RUN   TestRoutePickListsAreIndependent
    picklist_behavior_test.go:89: pick list WO-A lines = [{SKU:P-GLOVES Qty:2} {SKU:P-TAPE Qty:1} {SKU:P-DDD Qty:3}], want [{SKU:P-GLOVES Qty:2} {SKU:P-TAPE Qty:1} {SKU:P-AAA Qty:2}]
    picklist_behavior_test.go:92: pick list WO-A total qty = 6, want 5
    picklist_behavior_test.go:89: pick list WO-B lines = [{SKU:P-GLOVES Qty:2} {SKU:P-TAPE Qty:1} {SKU:P-DDD Qty:3} {SKU:P-CCC Qty:4}], want [{SKU:P-GLOVES Qty:2} {SKU:P-TAPE Qty:1} {SKU:P-BBB Qty:1} {SKU:P-CCC Qty:4}]
    picklist_behavior_test.go:92: pick list WO-B total qty = 10, want 8
--- FAIL: TestRoutePickListsAreIndependent (0.00s)
=== RUN   TestRoutePickListsWithSingleOrder
--- PASS: TestRoutePickListsWithSingleOrder (0.00s)
=== RUN   TestRoutePickListsWithoutStagingLines
    picklist_behavior_test.go:142: pick list WO-A lines = [{SKU:P-BBB Qty:2}], want [{SKU:P-AAA Qty:1}]
--- FAIL: TestRoutePickListsWithoutStagingLines (0.00s)
=== RUN   TestRoutePickListsMutationDoesNotLeak
    picklist_behavior_test.go:167: second pick list staging qty = 99, want 2
--- FAIL: TestRoutePickListsMutationDoesNotLeak (0.00s)
FAIL
FAIL	opsflow/internal/inventory	0.002s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/inventory/ -run "TestRoutePickListsAreIndependent|TestRoutePickListsMutationDoesNotLeak|TestRoutePickListsWithoutStagingLines|TestRoutePickListsWithSingleOrder" -count=1 -v
=== RUN   TestRoutePickListsAreIndependent
    picklist_behavior_test.go:89: pick list WO-A lines = [{SKU:P-GLOVES Qty:2} {SKU:P-TAPE Qty:1} {SKU:P-DDD Qty:3}], want [{SKU:P-GLOVES Qty:2} {SKU:P-TAPE Qty:1} {SKU:P-AAA Qty:2}]
    picklist_behavior_test.go:92: pick list WO-A total qty = 6, want 5
    picklist_behavior_test.go:89: pick list WO-B lines = [{SKU:P-GLOVES Qty:2} {SKU:P-TAPE Qty:1} {SKU:P-DDD Qty:3} {SKU:P-CCC Qty:4}], want [{SKU:P-GLOVES Qty:2} {SKU:P-TAPE Qty:1} {SKU:P-BBB Qty:1} {SKU:P-CCC Qty:4}]
    picklist_behavior_test.go:92: pick list WO-B total qty = 10, want 8
--- FAIL: TestRoutePickListsAreIndependent (0.01s)
=== RUN   TestRoutePickListsWithSingleOrder
--- PASS: TestRoutePickListsWithSingleOrder (0.00s)
=== RUN   TestRoutePickListsWithoutStagingLines
    picklist_behavior_test.go:142: pick list WO-A lines = [{SKU:P-BBB Qty:2}], want [{SKU:P-AAA Qty:1}]
--- FAIL: TestRoutePickListsWithoutStagingLines (0.00s)
=== RUN   TestRoutePickListsMutationDoesNotLeak
    picklist_behavior_test.go:167: second pick list staging qty = 99, want 2
--- FAIL: TestRoutePickListsMutationDoesNotLeak (0.00s)
FAIL
FAIL	opsflow/internal/inventory	0.084s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/inventory/ -run 'TestRoutePickListsAreIndependent|TestRoutePickListsMutationDoesNotLeak|TestRoutePickListsWithoutStagingLines|TestRoutePickListsWithSingleOrder' -count=1 -v
2. 全量回归通过：go test ./... -count=1（本仓库全量可跑，未做范围收敛）
3. linux/amd64 与 linux/arm64 两个架构下 go build ./...、go vet ./... 与 go test ./... 均通过
4. 断言的是公开行为：PlanRoute 返回的每张 PickList 的完整 Lines 内容与 TotalQty，以及各张单子之间的独立性；断言完整内容而不只是长度
5. 不得通过修改或跳过测试、放宽断言使结果变绿
