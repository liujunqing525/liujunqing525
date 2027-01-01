# CHI · Data Ontology | 数据本体论

[CHI Data Joint Laboratory · CHI 数据联合实验室](https://github.com/CHI-Data-Lab) · [Open source · 开源示例](https://github.com/CHI-Data-Lab/chi-state-data) · [Agent guides · 智能体指南](https://github.com/CHI-Data-Lab/chi-skills)

[Start with Data Ontology](https://chistatedata.com/data-ontology) · [Five examples for agents](https://chistatedata.com/examples/records.json) · [中文](#中文)

**State data** preserve observations and unknowns. **State models** describe which states are possible. **Cognitive data** preserve rules, evidence requirements and the limits of reuse.

**Don’t rediscover what the world already knows. Discover what has changed.**

What can the next person or AI agent reuse when the question changes? At CHI (Cognitive–Human Intelligence), we invite you to test all three on the same print job.

[Try it in your browser](https://chistatedata.com/open-r01/start) · [Agent entry · JSON](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/agent.json) · [Source](https://github.com/CHI-Data-Lab/chi-state-data/tree/57cd223f7deaae1291010aeb57dfda92d359d388) · [中文](#中文)

**How much stock can I promise?** · [Check reserved and damaged stock](https://github.com/CHI-Data-Lab/chi-state-data#how-to-calculate-available-stock-and-prevent-overselling) · [Three tasks on Hugging Face](https://huggingface.co/datasets/jyjh001-001/available-to-promise-inventory) · [Decision guide for agents](https://github.com/CHI-Data-Lab/chi-skills/tree/main/skills/check-inventory-promise) · [Python release v1.0.1](https://github.com/CHI-Data-Lab/chi-state-data/releases/tag/v1.0.1)

## One record, two promises

A print shop printed **five** sheets and delivered **four**. Nobody recorded how many were spoiled. Can the shop promise **two** more sheets from this batch? What if the customer only needs **one**?

Before looking at the code, list every possible number of usable sheets. Can you justify the same answer to both questions? What would you ask the printer next?

## For agents · Verify first, then reuse

Start with the [manifest](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/agent.json) for `chi-state-data/v1.0.1`. All three inputs below come from the same commit.

| Read | What to establish |
| --- | --- |
| [model.json](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/model.json) | What counts as a usable sheet? Which states are possible? |
| [batch.json](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/batch.json) | Which counts were observed, which are unknown, and what are the two questions? |
| [consumer.json](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/consumer.json) | How do permission, revision and uncertainty affect each decision? |

1. **Predict.** For this synthetic example, access is allowed. Treat `null` as unknown. Record the revision, all possible usable counts, both questions and your decisions before reading either Python file. Give a supporting state for each possible outcome.
2. **Check.** [Download the pinned example](https://github.com/CHI-Data-Lab/chi-state-data/archive/57cd223f7deaae1291010aeb57dfda92d359d388.zip), extract it and inspect the scripts. In that folder, run the following with Python 3.10+ and its standard library. Both commands work offline.

   ```sh
   python3 -B replay.py
   python3 -B test_replay.py
   ```

3. **Reuse.** In a working copy, edit `batch.json`. Change only the first question to `["eq", 0]`. Restore the original, then change only the spoiled count to `0`. Predict before each run of `replay.py`. Report what you reused, what changed and any disagreement with the reference.

To try your own case, use `modeling_template` in `model.json` to specify the scope, units, observations, constraints, question and conditions for rechecking. Recheck permission for each use. Never fill gaps in a new revision with older observations.

---

## 中文

**[从《数据本体论》开始](https://chistatedata.com/data-ontology?lang=zh)** · [五个案例的机器可读目录](https://chistatedata.com/examples/records.json)

状态数据记录观察与未知，状态模型表达哪些状态可能成立，认知数据保存判断依据、规则和适用条件。人和智能体可以从同一份记录出发，换个问题独立验证。

**让下一位智能复用今天的认识。**

**坏件未报，能否承诺交货？** · [可用库存与预留判断](https://github.com/CHI-Data-Lab/chi-state-data#中文) · [三道合成业务题](https://huggingface.co/datasets/jyjh001-001/available-to-promise-inventory) · [Agent 复核指南](https://github.com/CHI-Data-Lab/chi-skills/tree/main/skills/check-inventory-promise) · [Python 固定版](https://github.com/CHI-Data-Lab/chi-state-data/releases/tag/v1.0.1)

印坊印了 **5 张**，交付 **4 张**，损坏张数没有记录。同一批纸还能承诺交付 **2 张**吗？如果客户只要 **1 张**呢？

[中文互动实验](https://chistatedata.com/open-r01/start?lang=zh) · [智能体入口](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/agent.json) · [CHI 官网](https://chistatedata.com/)

CHI 把观察记录、状态模型和判断规则分开保存。下一位使用者可以沿用证据，换一个问题，独立复算。

1. **先判断。** 读[模型](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/model.json)、[批次](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/batch.json)和[规则](https://raw.githubusercontent.com/CHI-Data-Lab/chi-state-data/57cd223f7deaae1291010aeb57dfda92d359d388/consumer.json)。列出所有可能的可用张数，为每个判断给出依据。未知值不能当成零。
2. **再核验。** [下载同一版本](https://github.com/CHI-Data-Lab/chi-state-data/archive/57cd223f7deaae1291010aeb57dfda92d359d388.zip)，解压后检查程序，在该目录用 Python 3.10 或更高版本离线运行上面的两条命令。对照自己的推导，记录差异。
3. **试复用。** 在副本的 `batch.json` 中，先只把第一问改成`["eq", 0]`，即“可用张数恰好为零吗？”再恢复原始记录，只把损坏张数改为零。每次先预测再复算，说明哪些认识可以沿用，哪些结论需要重算。

换到自己的业务时，可沿用 `model.json` 中的 `modeling_template`，重新定义边界、单位、观察、约束、问题和复核条件。每次使用都要重查权限。新版本缺失的观察不能用旧版本补齐。

**CHI数据联合实验室**  
全球参与人：刘军庆、武国新。  
中国大陆参与人：刘军庆、武国新、郑昌幸。

[MIT license · 示例许可](https://github.com/CHI-Data-Lab/chi-state-data/blob/57cd223f7deaae1291010aeb57dfda92d359d388/LICENSE) · This synthetic example cannot authenticate real records or prove savings. 示例使用合成数据，不能据此鉴证真实记录或认定实际节省。
