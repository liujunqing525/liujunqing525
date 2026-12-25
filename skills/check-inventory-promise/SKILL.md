---
name: check-inventory-promise
description: Check whether an order can be promised when damaged or scrapped inventory is unknown. Use for available-to-promise arithmetic, warehouse shortages and alternative quantities in a single stock snapshot.
---

# Can the desk promise the order?

Work locally from a single snapshot. This is a calculation guide only. Do not book stock, send data to a service or commit an order.

1. Record the snapshot, unit, total, held, requested quantity and any damage evidence. With physical stock on hand, held means reservations only. With the original batch total, held means shipments plus any separate reservations. Confirm that held and damaged do not overlap and that there are no other claims. Ask for clarification if these assumptions fail. Never carry a damage count over from a different stocktake.
2. Use nonnegative integer counts up to 999999 and a positive request. Stop for conflicting or out-of-range data. Let F = total minus held. Stop if F is negative, or confirmed damage exceeds F or its stated cap.
3. With no damage evidence the range starts at zero. If inspection found L damaged units so far, the lower end becomes L. The upper end is min(F, cap) or F without a cap. Stop if the lower end exceeds the upper end or a reported total contradicts the observations. Only a final total sets both endpoints equal. Available stock ranges from F minus maximum damage through F minus minimum damage.
4. YES if the lower end covers the request. NO if the upper end falls short. Otherwise HOLD and ask whether damage exceeds F minus request. Give the two endpoint calculations as evidence.
5. For an alternative request, change only that number. For a confirmed count, replace the unknown value and calculate again. Record each input, assumption, range, decision and unresolved fact for the next shift. If any assumption changes, recheck it before reuse.

## Optional public practice

[Three synthetic cases](https://chistatedata.com/examples/agent.json) · [JSONL on Hugging Face](https://huggingface.co/datasets/jyjh001-001/available-to-promise-inventory) · [Interactive warehouse example](https://chistatedata.com/examples/warehouse)

Cross-check the endpoints by enumerating every possible loss for a small case. The [separate Python print-shop demo](https://github.com/liujunqing525/chi-state-data/releases/tag/v1.0.1) only accepts counts from 0 through 5. Its code and license apply to that repository.

## 中文复核

在同一次盘点内，先确认预留或已发数量与坏件互不重叠。坏件未报时保留所有可行数量，不能沿用昨天的记录。最差情况也够才可承诺，最好情况仍不够就拒绝，其余待核。备选订单分别计算，数据冲突则先核实。质检未结束，已发现的坏件只确定损失下限。数量下限超过上限时停止判断。只有最终确认的总数才能同时确定上下限。仅作计算演练。

[备件](https://chistatedata.com/examples/inventory?lang=zh) · [仓库](https://chistatedata.com/examples/warehouse?lang=zh) · [客服](https://chistatedata.com/examples/delivery?lang=zh)
