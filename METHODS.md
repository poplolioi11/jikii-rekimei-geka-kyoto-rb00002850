# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、20 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。目次中原名冊通常是每面橫向六個人欄、每欄縱向八格。左右書面以原圖為準，欄由右而左、同欄格由上而下。格內細分直欄以全形空格分開。原本未設固定欄標，正文不按資料意義重排；朱書、墨書、兩色相疊及空格在格位標記分開。

採 AI 輔助直接回圖讀格，局部取館方較高解析影像核對細字與印記。逐幅評估正向書寫、格線、朱墨、疑難筆畫及未填格。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，朱墨與格起點採 `note`，空格的格位亦保留。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 20 canvases were inspected against the source images with AI assistance. AI-assisted direct image reading was used. Higher-resolution views helped examine some small writing and stamps.Each ruled face ordinarily has six lanes, read from right to left, with eight tiers read from top to bottom. Layout within a tier is preserved with ideographic spaces between narrow vertical subcolumns. Blank cells and vermilion, black or mixed ink can be traced to the original chart position. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00002850) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00002850/manifest.json)
