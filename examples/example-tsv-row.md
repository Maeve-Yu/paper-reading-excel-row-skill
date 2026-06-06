# TSV / Pipe 单行输出示例

复制下面 TSV 代码块中的整行，粘贴到 Excel 的下一空行。

> 注意：`重要度`、`是否已读`、`来源`、`阅读方式` 四个字段由用户自己填写，因此这里统一输出 `【用户填写】`。

```tsv
【用户填写】	2026-06-06	【用户填写】	【用户填写】	MDM；线性规划；鲁棒优化	理论建模型 + 决策优化型	A Nonparametric Approach with Marginals for Modeling Consumer Choice	待评估	【用户填写】	Yanqiu Ruan	2026	Management Science	未提及/待补充	discrete choice；nonparametric modeling；optimization；additive perturbed utility model	否	离散选择模型在消费者选择、营销、交通和运营管理中广泛使用，但 MNL 表达能力有限，RUM 计算复杂，深度学习模型小样本下可靠性不足。	提出 MDM 可表示性充要条件，并通过 LP、鲁棒优化和 MICP 进行一致性验证、预测和拟合。	MDM 拟合能力接近 RUM，但计算更快，在真实和合成数据中表现出较好的预测性能。	MDM 在表达能力与计算效率之间取得平衡，适合有限选择数据下的非参数建模和收益预测。	不同商品组合下的消费者选择概率、产品收益、新商品组合。	MDM 一致性判断、best-fitting choice probabilities、新组合销量/收益预测区间。	理论	解决有限 choice data 下选择模型既要有表达力又要可计算的问题，并服务于收益预测和商品组合优化。	给出 MDM 可表示 choice probabilities 的精确刻画，并将验证问题转化为多项式规模 LP。	可借鉴其“结构性假设—可验证约束—鲁棒预测”的研究范式，用于交通需求演化诊断。	本文提出一种非参数 MDM 消费者选择建模方法，用可计算优化框架实现选择行为刻画与收益预测。	未摘录	AI辅助阅读，需人工复核	对交通研究的启发是，不一定只做黑箱预测，可以先定义行为演化假设，再设计可验证约束与预测框架。
```

如果 TSV 粘贴后全部进入一个单元格，请复制下面 Pipe 版本，粘贴后使用 Excel：**数据 → 分列 → 分隔符号 → 其他：|**。

```text
【用户填写】|2026-06-06|【用户填写】|【用户填写】|MDM；线性规划；鲁棒优化|理论建模型 + 决策优化型|A Nonparametric Approach with Marginals for Modeling Consumer Choice|待评估|【用户填写】|Yanqiu Ruan|2026|Management Science|未提及/待补充|discrete choice；nonparametric modeling；optimization；additive perturbed utility model|否|离散选择模型在消费者选择、营销、交通和运营管理中广泛使用，但 MNL 表达能力有限，RUM 计算复杂，深度学习模型小样本下可靠性不足。|提出 MDM 可表示性充要条件，并通过 LP、鲁棒优化和 MICP 进行一致性验证、预测和拟合。|MDM 拟合能力接近 RUM，但计算更快，在真实和合成数据中表现出较好的预测性能。|MDM 在表达能力与计算效率之间取得平衡，适合有限选择数据下的非参数建模和收益预测。|不同商品组合下的消费者选择概率、产品收益、新商品组合。|MDM 一致性判断、best-fitting choice probabilities、新组合销量/收益预测区间。|理论|解决有限 choice data 下选择模型既要有表达力又要可计算的问题，并服务于收益预测和商品组合优化。|给出 MDM 可表示 choice probabilities 的精确刻画，并将验证问题转化为多项式规模 LP。|可借鉴其“结构性假设—可验证约束—鲁棒预测”的研究范式，用于交通需求演化诊断。|本文提出一种非参数 MDM 消费者选择建模方法，用可计算优化框架实现选择行为刻画与收益预测。|未摘录|AI辅助阅读，需人工复核|对交通研究的启发是，不一定只做黑箱预测，可以先定义行为演化假设，再设计可验证约束与预测框架。
```
