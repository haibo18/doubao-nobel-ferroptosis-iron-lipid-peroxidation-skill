# 铁死亡（Ferroptosis）：铁依赖脂质过氧化介导的调节性细胞死亡

- 日期 / date: 2026-12-07 02:10 (Asia/Shanghai)
- 学科 / field: 生理学或医学（细胞死亡与氧化还原生物学 / 化学生物学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved
- 候选研究者 / associated researchers: Scott J. Dixon（Stanford）、Brent R. Stockwell（Columbia University）、Marcus Conrad（Helmholtz Munich / TUM）、Wan Seok Yang 等

## 研究背景

铁死亡（ferroptosis）是一种由铁依赖的脂质过氧化驱动的调节性细胞死亡形式，在形态、生化与遗传上区别于凋亡、未受调控的坏死、坏死性凋亡与自噬。这一概念与术语由 Dixon、Stockwell 及其同事于 2012 年正式提出：在一项以 RAS 选择性致死小分子 erastin 为工具的筛选中，他们观察到一种依赖细胞内铁、可被铁螯合剂与抗氧化剂抑制、而不被传统凋亡/坏死/自噬抑制剂阻断的非凋亡死亡，并命名为 ferroptosis；同时鉴定出小分子 ferrostatin-1 可强效抑制该过程。

机制上，铁死亡由两条相互衔接的轴共同决定：

1. **抗氧化防御轴（负调控）**：胱氨酸/谷氨酸反向转运体 system xc-（SLC7A11–SLC3A2）摄取胱氨酸，用于合成半胱氨酸与谷胱甘肽（GSH）；谷胱甘肽过氧化物酶 4（GPX4）以 GSH 为辅因子，将磷脂氢过氧化物还原为无毒的磷脂醇。GPX4 失活或 GSH 耗竭会解除对脂质过氧化的压制。
2. **过氧化与铁轴（正调控）**：含多不饱和脂肪酸（PUFA）的磷脂在 ACSL4、LPCAT3 等酶作用下富集于膜上，易被脂氧合酶（LOX）等氧化；细胞内不稳定铁（经转铁蛋白/转铁蛋白受体、铁蛋白自噬等途径供给）通过 Fenton 反应催化活性氧生成，放大磷脂过氧化链反应。

里程碑证据包括：

- **2012 年命名论文**：Dixon SJ, Lemberg KM, Lamprecht MR, Skouta R, Zaitsev EM, Gleason CE, Patel DN, Bauer AJ, Cantley AM, Yang WS, Morrison III B, Stockwell BR. *Ferroptosis: An Iron-Dependent Form of Nonapoptotic Cell Death.* Cell. 2012;149(5):1060–1072. DOI: 10.1016/j.cell.2012.03.042。
- **GPX4 核心调控**：Yang WS, SriRamaratnam R, Welsch ME, Shimada K, Skouta R, Viswanathan VS, Cheah JH, Clemons PA, Shamji AF, Clish CB, Brown LM, Girotti AW, Cornish VW, Schreiber SL, Stockwell BR. *Regulation of Ferroptotic Cancer Cell Death by GPX4.* Cell. 2014;156(1–2):317–331。该工作通过靶向代谢组学与化学蛋白质组学证明 RSL3 直接共价抑制 GPX4，GPX4 过表达或敲低调控多种铁死亡诱导物的致死性；在 177 个癌细胞系中发现弥漫大 B 细胞淋巴瘤与肾细胞癌对 GPX4 调控的铁死亡尤为敏感，并在异种移植小鼠模型中观察到诱导物抑制肿瘤生长。
- **前史线索**：2008 年 Conrad 等报道 GPX4 基因失活可诱发可被 α-生育酚（维生素 E）抑制的脂质过氧化型非凋亡死亡，提示 GPX4 控制一条独立的氧化死亡通路。

该方向在肿瘤（诱导铁死亡清除耐药或难治疗肿瘤）、神经退行、缺血再灌注损伤与器官纤维化等场景中受到转化研究关注。需要说明：截至本次调研，未检索到拉斯克奖、科学突破奖或 Clarivate 引文桂冠奖公开授予本方向人物；已公开的荣誉多为区域/学会级奖项（如 Conrad 获 2024 年 ECDO Excellence Award、2024 年 Galenus-von-Pergamon-Preis、2025 年 Paul-Martini-Preis）。

## 待解命题

核心开放命题：在给定细胞状态下，铁死亡是否由「system xc- 摄取胱氨酸 → GSH 合成 → GPX4 还原磷脂过氧化物」这一抗氧化能力与「PUFA-磷脂底物富集 + 不稳定铁催化 + LOX/自由基链反应」这一过氧化负荷之间的平衡所决定；当抗氧化轴跌破阈值时，脂质过氧化是否不可逆地走向质膜损伤与细胞死亡。

形式化上可概括为一个阈值判断：设抗氧化防御水平为 A（GSH 可用性、GPX4 活性等），过氧化负荷为 L（PUFA-磷脂丰度、不稳定铁池、LOX 活性等），则铁死亡趋向于在 L/A 超过某一临界阈值时触发。本仓库仅以 Lean 4 开放命题 stub 登记该定性命题，不声称已给出可证明的数学模型或定理。

## 预期贡献

- **基础生物学**：厘清一条独立于 caspase 凋亡、gasdermin 焦亡与坏死性凋亡的调节性死亡通路，及其与代谢、铁稳态、氧化还原信号的耦合关系。
- **肿瘤治疗**：寻找 GPX4、system xc-、ACSL4、铁代谢等节点的诱导铁死亡策略，用于常规凋亡抵抗或难治型肿瘤；理解不同组织/癌种的铁死亡敏感性差异。
- **组织保护**：在神经退行、缺血再灌注、纤维化等过度死亡场景中，评估 ferrostatin-1 类脂质过氧化抑制剂或铁螯合策略的保护价值。
- **方法学**：建立区分铁死亡与其他死亡形式的生化/遗传判据（铁依赖、脂质 ROS、不被 caspase/gasdermin 通路抑制剂阻断等）。

## 局限与风险

- 铁死亡的分子网络仍在演进：除 GPX4 外，FSP1/CoQ10、GCH1/ BH4、DHODH 等平行防御轴已被报道，单一「GPX4 中心」模型不足以解释全部敏感性。
- 体内与临床证据有限：多数机制结论来自细胞系与小鼠模型；可成药探针（如 RSL3）溶解性与 ADME 性质受限，临床转化尚待验证。
- 阈值模型是定性描述，目前缺乏在多种生理/病理条件下统一、可量化的铁死亡判据；铁死亡与其他死亡形式之间存在交叉与相互转化。
- 本仓库的「有望获奖」判断基于公开研究热度、里程碑论文与转化影响力，不构成获奖预测，也不代表原创科研成果。

## 关键资料 References

1. Dixon SJ, Lemberg KM, Lamprecht MR, et al. *Ferroptosis: An Iron-Dependent Form of Nonapoptotic Cell Death.* Cell. 2012;149(5):1060–1072. DOI: 10.1016/j.cell.2012.03.042. https://doi.org/10.1016/j.cell.2012.03.042
2. Yang WS, SriRamaratnam R, Welsch ME, et al. *Regulation of Ferroptotic Cancer Cell Death by GPX4.* Cell. 2014;156(1–2):317–331. PubMed: 24439385. https://pubmed.ncbi.nlm.nih.gov/24439385/ ；全文：https://www.cell.com/cell/fulltext/S0092-8674(13)01544-4
3. Stockwell BR, et al. *Ferroptosis turns 10: Emerging mechanisms, physiological functions, and therapeutic applications.* Cell. 2022. 全文：https://www.cell.com/cell/fulltext/S0092-8674(22)00708-5 ；PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC9273022/
4. *Targeting Ferroptosis to Iron Out Cancer.* Cancer Cell. 2019. https://www.cell.com/cancer-cell/fulltext/S1535-6108(19)30197-7
5. Helmholtz Munich: Award-Winning Ferroptosis Expert Marcus Conrad（机构与公开奖项记录）. https://www.helmholtz-munich.de/en/newsroom/news-all/artikel/award-winning-ferroptosis-expert-marcus-conrad
6. Stanford Profiles: Scott Dixon. https://profiles.stanford.edu/scott-dixon
7. The Dixon Laboratory, Stanford: People. https://www.dixonlaboratory.com/people
8. Stockwell Laboratory, Columbia University（2022 综述 PDF）. https://stockwelllab.fas.columbia.edu/sites/default/files/content/Publications/Stockwell_Cell_2022.pdf

## 仓库结构

- README.md：本中文摘要。
- README.en.md：与中文章节逐条对齐的英文版。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement / candidate，sorry 标记开放目标）。
- lakefile.toml：Lake 工程配置，lean_lib 名为 NobelDaily。
- lean-toolchain：固定 Lean 4 工具链版本。
- .gitignore：忽略构建产物与清单文件。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库以 Apache-2.0 许可发布；内容为公开课题调研与形式化占位，不构成医疗建议或用药指导。

## 诚实边界 / Honesty Boundary

- 「有望获奖」是基于公开热度、里程碑论文与既有影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。
- 本仓库不存储、也不提交任何凭证、token 或密码；外部写入以 GitHub OAuth 登录态为准。
