# 复现与验证 | Running the packages

[总目录 · Overview](../README.md)　·　[图注与补表 · Legends and tables](../02_Reference/README.md)

## 01　选择工作流程 | Choose a workflow

**复现**　[ThixoSim-Reproduction-2.1.0.zip](ThixoSim-Reproduction-2.1.0.zip) 包含求解器、选定区间的输入、核对程序和一个中英双语 Notebook。可先打开 `guide_bilingual.pdf` 和 `Notebook.html` 了解步骤。

**Reproduction**　The package includes the solver, inputs for the selected intervals, numerical checks and one bilingual notebook. For a first look, open `guide.pdf` or `Notebook.html`.

**验证**　[ThixoSim-Verification-2.1.0-Notebook.zip](ThixoSim-Verification-2.1.0-Notebook.zip) 适合独立检查存档、逐组数值和图源。它保留 2.1.0 验证包全部 382 个原文件，增加独立运行环境、双语 Notebook 和逐组查数表。复现包也内含同一套验证记录。只做复算时，下载复现包即可。

**Verification**　This edition checks archived observations, numerical results and figure data independently. It preserves all 382 original verification files and adds its own runtime, a bilingual notebook and case tables. The reproduction package contains the same verification records. Reproduction alone is sufficient for rerunning the selected intervals.

## 02　准备文件 | Arrange the files

使用 Windows 10 22H2 或 Windows 11 x64。将所选 ZIP 解压到可写的短路径，例如 `D:\Thixo`。复算建议预留约 2 GB。若系统自动生成同名外层目录，请以直接包含 `Run.cmd` 的文件夹为准。不要从压缩软件窗口内启动。

Use Windows 10 22H2 or Windows 11 x64. Extract the selected ZIP to a short writable path such as `D:\Thixo`. Allow about 2 GB for reproduction. If extraction creates an extra folder, locate the folder that directly contains `Run.cmd`. Start the program from the extracted folder.

```text
D:\Thixo\
  ThixoSim-Fields-2.1.0.zip
  ThixoSim-Reproduction-2.1.0\
    Run.cmd
    ThixoSim.ipynb
    README_bilingual.md
    ...
  ThixoSim-Verification-2.1.0-Notebook\
    Run.cmd
    Verification.ipynb
    README.md
    ...
```

**可选原场**　[ThixoSim-Fields-2.1.0.zip](ThixoSim-Fields-2.1.0.zip) 保持压缩状态和原文件名，放在示例位置。仅需上图中的一个解压文件夹。添加前请退出正在运行的会话，随后重新运行。扩展核对遍历 9,401,895 条三角形记录，重算 841 个状态的支架均值与峰值及 19 条路径积分。缺少原场包时，基础流程仍核对归档读数，并从单元表重算图 3f 的 12 帧。

**Optional fields**　Keep the original Fields ZIP compressed and in the position shown. Only one extracted folder is necessary. Finish any active session before adding the ZIP and starting again. The extended check processes 9,401,895 triangle records, reconstructs means and peaks for 841 scaffold states and calculates 19 path integrals. Without Fields, the base workflow checks stored readings and recomputes 12 frames in Fig. 3f from element tables.

## 03　执行与读数 | Run and inspect

双击所选包最外层的 **Run.cmd**。保持窗口打开，每次只运行一个会话。已有 Jupyter 时，也可从同一目录打开相应的 Notebook，在 Python 3.12 内核中重启并运行所有单元。编辑或保存输出时请另存副本。每次运行都有新的时间戳目录。

Open the outer **Run.cmd** in the chosen package and keep the window open. Run one session at a time. Alternatively, open the notebook from its own directory in Jupyter, restart a Python 3.12 kernel and run all cells. Save edits or outputs as a separate copy. Each run creates a new timestamped folder.

| 入口 · Entry | 查看结果 · Where to look |
|---|---|
| `ThixoSim.ipynb` · 24 个代码单元 · 24 code cells | `notebook_runs/<session>/Results.html` · `summary.json` · `atlas/` |
| `Verification.ipynb` · 9 个代码单元 · 9 code cells | `checks/<session>/Report.html` · `Summary.json` · `figures/` |
| `Run.cmd` | `executions/<session>/` 下的带输出 Notebook · executed notebook with outputs |

核对算例时查看验证包中的 `Tables/Case_matrix.csv`。核对图中某一点时，在对应的 `V1.csv` 至 `V4.csv` 中按面板字母和组别定位，再查 `Sources.csv`。空白值表示缺少可比读数或该项不适用。若程序报错，保留本次日志，先核对文件名与校验值，再在新目录解压原包。

For a case, see `Tables/Case_matrix.csv` in Verification. For a plotted value, select the panel letter and group in `V1.csv` through `V4.csv`, then consult `Sources.csv`. Blanks indicate unavailable or inapplicable readings. If execution stops, keep the logs, check filenames and digests, and extract the original archive to a fresh directory.

## 04　论文图表 | Manuscript source data

[Source_Data_Fig_S8_Tables.zip](Source_Data_Fig_S8_Tables.zip) 中，`data/figure3f.csv` 对应主图 3f，`data/case_summary.csv` 和 `data/observations.csv` 提供补图 8 的分组与逐帧读数，`Table_values` 提供补表 1–5 的 14 份 CSV。查看数据无需安装软件依赖。如需重绘，按包内 `README_ZH-EN.md` 准备 Python 3.12、`requirements.txt` 所列版本与字体，再依次执行核对、绘图和制表命令。脚本复现程序排版稿，后续在 Illustrator 中手工调整的版面另行保留。

In the source ZIP, `data/figure3f.csv` covers Fig. 3f. The files `data/case_summary.csv` and `data/observations.csv` hold the case summaries and individual observations for Supplementary Fig. 8. The `Table_values` folder contains 14 CSVs for Supplementary Tables 1–5. To redraw the plots, follow `README_EN.md` in that ZIP. It lists Python 3.12, the dependencies in `requirements.txt`, fonts and the order of the scripts. The scripts reproduce the programmatic layout. Later manual Illustrator edits remain separate.
