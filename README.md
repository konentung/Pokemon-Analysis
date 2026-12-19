# 寶可夢進化時，能力值加在哪裡？

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/konentung/Pokemon-Analysis/blob/main/%E5%AF%B6%E5%8F%AF%E5%A4%A2%E9%80%B2%E5%8C%96%E5%88%86%E6%9E%90.ipynb)

寶可夢進化後能力值會增加，但每隻寶可夢「加在哪裡」並不一樣。本專案自行整理第 1～6 世代的進化關係，分析進化前後六項能力值（種族值）的變化。

**分析報告**：<https://konentung.github.io/Pokemon-Analysis/>

## 研究問題

1. 不同屬性的寶可夢進化時，分別把能力值加在哪裡？
2. 第 1 次進化、第 2 次進化和 Mega 進化，增加的幅度和分配方式有什麼不同？
3. 把每條進化鏈的成長看成一個「方向」，哪些寶可夢的成長方式最像？

## 資料集

### 主要資料：Pokemon with stats

- 來源：Kaggle「[Pokemon with stats](https://www.kaggle.com/datasets/abcsds/pokemon)」（Alberto Barradas）
- 檔案：`Pokemon.csv`，共 800 筆，涵蓋第 1～6 世代，包含 49 筆 Mega 進化和部分不同形態
- **本 repo 不附資料檔**，請自行從 Kaggle 下載 `Pokemon.csv`

| 欄位 | 說明 |
| --- | --- |
| `#` | 全國圖鑑編號（Mega 進化、不同形態與原本的寶可夢同號） |
| `Name` | 名稱 |
| `Type 1`、`Type 2` | 第一、第二屬性（單屬性的 `Type 2` 為空） |
| `Total` | 六項能力值總和 |
| `HP`、`Attack`、`Defense`、`Sp. Atk`、`Sp. Def`、`Speed` | 六項能力值（種族值） |
| `Generation` | 世代（1～6） |
| `Legendary` | 是否為傳說寶可夢 |

### 外加資料：進化關係

原始資料沒有進化欄位，notebook 第 2 節自行整理「誰進化成誰」的清單，並與 [PokéAPI](https://github.com/PokeAPI/pokeapi) 的 `data/v2/csv/pokemon_species.csv`（`evolves_from_species_id` 欄位）核對。這份資料在執行時自動下載，不需要另外準備。

## 檔案說明

| 檔案 | 說明 |
| --- | --- |
| `寶可夢進化分析.ipynb` | 分析 notebook |
| `docs/index.html` | 分析報告網頁（GitHub Pages） |
| `environment.yml` | 本機執行用的 conda 環境 |

## 執行方式

**Google Colab**：點上方的 Open In Colab，選「執行階段 → 全部執行」，第 0 節會安裝套件並跳出視窗，上傳 `Pokemon.csv` 即可。

**本機**：把 `Pokemon.csv` 放在 notebook 同一個資料夾，再執行：

```bash
conda env create -f environment.yml
conda activate pokemon
jupyter lab
```
