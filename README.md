# 靈飛清楷 · Lingfei Qingkai (V6.0 玉律仙韻典藏版)

> **玉律森嚴 · 羽化登仙**  
> 以盛唐宰相、道經書家 **鍾紹京**（659–746）《靈飛經》四十三行墨跡本、《望雲樓本》、《渤海藏真本》及《轉輪聖王經》為骨血與神韻原型雕琢而成的開源中文小楷字體家族。

🌐 **在線試寫與官網**：[lingfei.wangda.today](https://lingfei.wangda.today)  
📦 **GitHub 倉庫**：[github.com/gradetwo/lingfei](https://github.com/gradetwo/lingfei)

---

![靈飛清楷 V6.0 烏絲欄豎排手卷](specimens/Lingfei_V6_Specimen_1_Wusilan_Scroll.png)

## 設計哲思 · 鍾紹京的「入世法度」與「出世仙心」

鍾紹京身為魏太傅鍾繇後裔、開元盛世宰相，平生廣藏二王真跡，又奉敕為玉真長公主繕寫道經《靈飛經》。其書法獨絕之處，在於 **「貴氣而不驕，仙氣而不飄，法度森嚴而意態飛動」**：

1. **玉律齊整（九成法度）**：全庫 9,574 漢字歸一至標準 `960u` 字面網格與絕對中軸對齊（字高標準差僅 `31.8–33.7u`），簡字與繁字同框勻稱，無論長文排版、現代介面抑或古籍烏絲欄豎排皆珠聯璧合。
2. **提按四倍反差（肉豐骨勁）**：凌空露鋒入筆（`0.18w`）→ 飽墨鋪毫重按（`1.38w`）→ 玉簪纖腰（`0.28w`）→ 凌虛收鋒，賦予正楷行書般的呼吸與情緒。
3. **中宮緊結 · 主筆大開**：字心向心收束如玉在淵，主橫、蘭葉撇、懸針豎、鵝頸豎彎鉤與仙鶴展翅雁尾捺舒展清貴。
4. **游絲如煙 · 啟承顧盼**：在三點水、心字底及親密點畫間融入克制的微絲牽帶，令靜止字形流露活態行氣。

## 三字重譜系與零瑕疵質檢（34,830 字形實例 · 0 瑕疵）

| 字重 | 檔名 | 字形總數 | TTF / WOFF2 | 全庫字高均值 (標準差) | 筆畫半徑均值 (標準差) | 瑕疵數 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Light 300 墨跡仙骨** | `LingfeiQingkai-Light` | 11,610 | 9.40 MB / 4.52 MB | 782.1u (std 31.8u) | 2.28 px (std 0.31) | **0** |
| **Regular 400 靈飛仙楷** | `LingfeiQingkai-Regular` | 11,610 | 9.52 MB / 4.58 MB | 793.4u (std 32.5u) | 2.89 px (std 0.27) | **0** |
| **Bold 700 望雲玉潤** | `LingfeiQingkai-Bold` | 11,610 | 9.44 MB / 4.64 MB | 809.8u (std 33.7u) | 3.79 px (std 0.40) | **0** |

![三字重譜系](specimens/Lingfei_V6_Specimen_2_Three_Weights.png)
![字面法度與仙韻微距](specimens/Lingfei_V6_Specimen_3_Uniformity_and_Soul.png)

## 快速引入（CSS / Webfont）

```css
@import url('https://lingfei.wangda.today/css/lingfei-fonts.css');

body {
  font-family: 'Lingfei Qingkai', serif;
  font-feature-settings: "calt" 1, "palt" 1;
}

/* 古籍烏絲欄豎排 */
.scroll {
  writing-mode: vertical-rl;
  font-feature-settings: "vert" 1, "vpal" 1, "calt" 1;
}
```

## OpenType 排版特性
- `calt`：上下文筆勢替換（626 個高頻字 × 2 組微律動變體，零字面跳動）
- `ss01`：玉律仙韻風格集（更鮮明的中宮收緊與仙鶴雁尾）
- `vert` / `vhal` / `vpal`：烏絲欄豎排標點（涵蓋 `。，、：；「」『』《》（）【】—…`）
- `halt` / `palt` / `tnum`：橫排標點擠壓與等寬表格數字

## 授權協議
- **CJK 字形**：依 **Arphic Public License (1999)** 開源（源自 Make Me a Hanzi / 文鼎公眾授權骨架）。
- **拉丁字母與數字**：源自 **DejaVu Serif**（Bitstream Vera / Public Domain）。
- **構建腳本與官網源碼**：MIT License。詳見 [`LICENSE`](LICENSE)。

> **协议一句话**：汉字 Arphic PL 1999，西文 DejaVu Serif（Bitstream Vera 条款）。嵌入 app 免授权，商用亦可，保留 LICENSE 与版权声明即可。改字体再分发，须同协议开放并注明改动。只用不改，你的 app 代码协议不受影响。
