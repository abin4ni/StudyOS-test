---
version: alpha
name: StudyOS
description: "繁體中文備考、排課與試卷檢討工具"
colors:
  primary: "#151B20"
  background: "#E9EDF2"
  surface: "#FBFCFD"
  text: "#151B20"
  selection: "#CBE942"
  dark-background: "#181E23"
  dark-surface: "#222A31"
  dark-primary: "#E5EDF1"
  dark-text: "#F1F5F7"
typography:
  body:
    fontFamily: "Geist, system-ui, PingFang TC, Microsoft JhengHei, LINE Seed TW, sans-serif"
    fontSize: "1rem"
    lineHeight: 1.58
rounded:
  sm: "14px"
  md: "18px"
  lg: "24px"
  light-card: "28px"
spacing:
  compact: "8px"
  light-card-gap: "14px"
  control-gap: "12px"
  section-gap: "16px"
components:
  button: {}
  dialog: {}
  field: {}
---

# StudyOS 介面約定

StudyOS 用於繁體中文排課、知識點複習、整卷作答與逐題檢討。以試卷原題號、日期與作答狀態組織資訊。手機先露出下一個可執行動作，寬版用額外空間並排內容與清單。

## StudyOS-test 淺色介面

- 指定色為冰霧銀灰 #E9EDF2（--bg-light）與青檸 #CBE942（--selection-fill）。青檸配墨黑文字，只用在選取位置與今日備考的重點操作。行事曆的淺色月／週選取底用冷灰 #DCE3E7，青檸只用於今天的日期圓標。作答和 △ 另用輪廓、選鈕或標記文字辨識。正誤、完成、警告與科目分類各自保留語意色。
- StudyOS 實作用色取自既有中性色票。卡片以 #FBFCFD 為底，正文 #151B20，次要文字 #56616C，細邊 #DCE3E7。卡片、搜尋框、浮動導覽以冷白透光和細高光分層。主要卡片圓角 28px，同組卡片基本間距 14px。按鈕、輸入與分段控制沿用膠囊，保留安全區、拖曳與彈簧落位。
- 拉丁正文首選 Geist，繁中沿用原系統字體。Pixelify Sans 僅用於今日備考到期題數的數字。日期、時間、題號與作答維持正文字體，04／20 是展示內容。
- 深色沿用現有炭灰與青綠主題及字型。實際變數見 index.html，鍵盤焦點由 --ui-focus 控制。

- 沿用 `.btn`、`.study-field`、`.study-actions` 和共用 `dialog`。主要動作用實底按鈕，次要操作沿用中性底。驗證與保存由原表單處理。
- 手機頁尾保留浮動導覽的安全區。長彈窗以一處為主要捲動區，重要操作保留可見，鍵盤焦點應可捲到操作列上方。
- 試卷以原題號定位。短題組直接呈現，長題組可以展開完整原文。檢討先看答案差異，詳解維持獨立欄位。
- 科目與章節使用原生下拉選單。日期與時間依現有平台元件處理，包含裝置原生欄位及既有的時分滾輪。

## 今日主卡材質

淺色「今日」主卡以 80% 冷白填色與細微高光呈現表面。短接觸陰影與淡環境陰影區分主卡與周邊卡片。優先用在當日課程清單，其次是有主要操作的備考卡。平面冰霧銀灰背景由填色和陰影建立層次。減少透明度及高對比模式使用實底。
