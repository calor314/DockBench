# DockBench · 分子对接工作台

[下载 Windows v15 测试版](https://github.com/calor314/DockBench/releases/download/v15/dockbench_pkg_v15.zip) · [版本记录](https://github.com/calor314/DockBench/releases) · [反馈问题](https://github.com/calor314/DockBench/issues)

DockBench 将结构导入、格式转换、批量对接、构象查看和报告导出放在同一个中文桌面界面中，方便药学学生和研究人员保留完整的操作记录。

DockBench is a Windows desktop interface for local molecular docking. It supports sequential and parallel jobs, redocking analysis and editable reports in Chinese and English. This repository distributes the Windows client and documentation. Docking engines are installed separately.

## v15 多链蛋白导入

输入 PDB 编号后点击「识别蛋白链与共晶配体」，再按配体名称、所属链和残基编号选择参考位点。工作台会填入 4 Å 内的邻近蛋白链。你可以勾选要保留的链，也可以用英文逗号分隔链号。只做重对接时，勾选验证并留空待测配体即可。

识别使用首个结构模型，链号区分大小写，当前受体输出支持单字符字母或数字链号。请核对生物学组装、缺失残基和辅因子。中英文 Word 报告会记录导入的受体链和参考位点。

## 快速开始

1. 下载 **dockbench_pkg_v15.zip**，完整解压到可写目录。为兼容旧版工具，建议使用英文和数字命名文件夹。
2. 双击 **DockBench.exe**。无需单独安装 Python，窗口依赖 Microsoft Edge WebView2 Runtime。
3. 打开「环境与路径」，点击「自动探测」。漏检时可用「选文件」或「打开文件夹」指定软件，核对版本后保存。
4. 导入本地文件，或联网从 RCSB PDB 和 PubChem 获取结构。核对蛋白链、口袋和配体信息。
5. 先预览计划，再运行。首次测试建议将同时运行配体数设为 1，确认流程后再增加并行任务。
6. 在结果区域查看构象、CSV 和 Word 报告。默认结果保存在程序旁的 runs 文件夹。

## 按功能准备外部软件

| 功能 | 软件 |
| --- | --- |
| 格式转换和结构准备 | Open Babel、MGLTools / AutoDockTools，取决于输入格式 |
| Vina 对接 | AutoDock Vina |
| AutoDock4 对接 | AutoDock4、AutoGrid4 和 MGLTools |
| 出图与后续查看 | PyMOL，另可选用 Discovery Studio |

请从各软件官方渠道获取并遵守相应许可。当前为公开测试版，尚未全面验证不同 Windows 环境和软件版本的兼容性。

## 如何阅读结果

重对接在受体原坐标系内比较重原子，按元素和距离推断键连并枚举映射。工作台以排名第一的构象校正 RMSD < 2 Å 为通过条件，另列所有可比较构象中的最低值。请人工核对复杂配体的原子对应关系。

AutoDock4 统计可解析的运行记录。Vina 统计输出构象，不能将构象数当作独立重复次数。不同引擎的分数不宜直接比较，对接结果不能证明实际亲和力或药效。

## 反馈与隐私

欢迎在 Issues 提供 Windows 版本、软件版本、复现步骤、预期结果和实际现象。提交截图或日志前请遮盖用户名、本机路径和未公开的研究数据。分享客户端请转发原始 ZIP。

## 文件校验

dockbench_pkg_v15.zip · SHA-256

    f93e1cdcef0c13dc30f31fa093d29a3fc160dad624ab67b8974a29e14b8510dc
