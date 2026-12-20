# 图注、补表和公式 | Legends, tables and equations

[总目录 · Overview](../README.md)　·　[运行说明 · Running the packages](../01_Packages/README.md)

## 查阅 | Reading guide

| 内容 · Contents | 中文与英文 · Chinese and English | English |
|---|---|---|
| 验证图 V1–V4、图注和逐图分析 · Verification figures, legends and analysis | [双语图解](Verification_Guide_ZH-EN.pdf) | [Guide](Verification_Guide_EN.pdf) |
| 补表 1–5 · Supplementary Tables 1–5 | [双语补表](Supplementary_Tables_ZH-EN.pdf) | [Tables](Supplementary_Tables_EN.pdf) |
| 参数、单位、公式及符号 · Parameters, units, equations and notation | [中英对照 Word · Bilingual Word](ThixoSim_Parameters_and_Equations_ZH-EN.docx) | 同一文档 · Same file |

**完整方法**　复现包的 `methods_bilingual.pdf` 与 `methods.pdf` 列出模型、方程和数值方法。验证包内 `verification/trace_bilingual.html` 将参数和公式对应到代码。`Tables/Case_dictionary.md` 解释 24 个算例的每一列。`Tables/Key_values.csv` 列出图注和正文说明中的 50 项数值及其来源。

**Full methods**　The reproduction package includes `methods.pdf` and `methods_bilingual.pdf`. In Verification, `verification/trace.html` maps equations and parameters to code. `Tables/Case_dictionary.md` defines the columns for all 24 cases. `Tables/Key_values.csv` traces 50 values in the legends and analysis to their sources.

## 版本与核对 | Versions and checks

- **复现和张量数据**　两个 ZIP 均为 2.1.0 原件。复现包的离线入口和 Jupyter 内核分别在独立目录完成过 24 个代码单元。两次完整执行均核对了 24 张数值表中的 6,633 行。两个入口使用同一台 Windows x64 主机。
  
  **Reproduction and Fields**　Both ZIPs retain their original 2.1.0 bytes. The offline launcher and a Jupyter kernel each executed all 24 code cells in separate directories on the same Windows x64 host. Both runs checked 6,633 rows in 24 numerical tables.

- **数值验证**　Notebook 版沿用原验证文件，新增独立入口。基础离线核对和附原场的 Jupyter 核对分别完成全部 9 个代码单元。两次重绘的 V1–V4 矢量图和 984 条绘图记录均与定稿一致。两次分别检出 21 和 23 项预设错误。新增的两项检查使用原场数据。
  
  **Verification**　The notebook edition adds a standalone entry point to the original verification files. The base offline run and the Jupyter run with Fields each completed all nine code cells. Both reproduced the four reference SVGs and all 984 plotting records exactly. The checks detected 21 and 23 deliberately introduced errors, respectively. Two controls require the tensor archive.

- **论文图表数据**　补图 8 绘图包的两份说明更新了复现包版本，新增 14 份补表 CSV 并重建校验清单。数据和绘图脚本沿用原件。重新生成的 14 份 CSV、英文 TIFF 及中英文 PNG 与程序排版定稿一致。补图 8 的分组表和 980 行观测表分别与 2.1.0 验证目录的 `atlas/input/S8.csv` 和 `evidence/observations.csv` 一致。
  
  **Manuscript data**　The two guides in the source package now point to the current reproduction version. The package adds 14 reference CSVs and an updated manifest. The data and plotting scripts are unchanged. The regenerated CSVs, English TIFF and both PNG editions matched the scripted reference exports. The case summary and 980 observations match `atlas/input/S8.csv` and `evidence/observations.csv` in the 2.1.0 verification directory.

## 文件完整性 | File integrity

[SHA256SUMS.txt](SHA256SUMS.txt) 收录本套文件中除清单本身外所有文件的摘要，路径从总目录开始。在包含 V1–V4 的总目录中打开 PowerShell，粘贴下列命令。程序发现缺失或不一致时会提示文件名。校验值用于识别文件变动，数值验证由 Notebook 完成。

The manifest covers every distributed file except the manifest itself. Paths begin at the top folder containing V1–V4. Open PowerShell in that folder and run the commands below. The check identifies missing or changed files. File digests check content integrity. The notebooks perform the numerical checks.

```powershell
$entries = Get-Content -LiteralPath '.\02_Reference\SHA256SUMS.txt' -Encoding UTF8
if ($entries.Count -ne 20) { throw 'Unexpected manifest length' }
foreach ($line in $entries) {
    $hash, $file = $line -split '  ', 2
    if (-not (Test-Path -LiteralPath $file -PathType Leaf)) { throw "Missing $file" }
    if ((Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash -ne $hash) {
        throw "Changed $file"
    }
}
Write-Output "Checked $($entries.Count) files"
```
