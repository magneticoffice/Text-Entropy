# Lexical Class Entropy Lab

**Lexical Class Entropy Lab v2.1** · Word-class statistics and entropy of Chinese and English text.

**Updated 2027-01-02:** new window interface (LabWeb beta 2.7) with corrections to file import and export, autosave, and the Stop button. Work autosaved by the former interface is not shown in the new one, but project files saved with "Export project" can be imported. The manuals still show the former interface. The former version remains in the commit history.

## Quick start

1. Choose [文本詞類熵分析_En.html](%E6%96%87%E6%9C%AC%E8%A9%9E%E9%A1%9E%E7%86%B5%E5%88%86%E6%9E%90_En.html) for English or [文本詞類熵分析_Zh.html](%E6%96%87%E6%9C%AC%E8%A9%9E%E9%A1%9E%E7%86%B5%E5%88%86%E6%9E%90_Zh.html) for Traditional Chinese. On GitHub, select **Download raw file**. You can also use **Code → Download ZIP** and extract the archive.
2. Open the downloaded HTML file in Chrome or Edge on a desktop computer. The program runs locally without installation.
3. Drop a document or paste text, then press Analyse.
4. Read the vocabulary overview, class shares and spacing.
5. Read the disorder section: relative entropy rate, z-score and transition map.
6. Compare the writing fingerprints of three or more texts, then save or export.

Both files contain the same application with different default languages. A fingerprint only shows which texts resemble which; it proves neither authorship nor AI use. Reading PDF files needs a network connection.

User manual: [PDF](TXT_User_Manual_EN.pdf) · [Word](TXT_User_Manual_EN.docx)

## 繁體中文

**2027-01-02 更新**：改為新的視窗介面（LabWeb beta 2.7），並修正檔案匯入與匯出、自動存檔及停止按鈕的問題。舊介面自動存檔的內容不會出現在新介面；用「匯出專案」存下的專案檔可以匯入。使用手冊仍是舊介面的畫面。舊版保留在版本紀錄（commit history）中。

統計中英文文本的詞彙與詞類（中文 12 類、英文 8 類），以熵與複雜度衡量詞類序列的有序程度，並可用 Burrows’ Delta 與主成分分析比較多篇文本的寫作指紋。

下載 [文本詞類熵分析_Zh.html](%E6%96%87%E6%9C%AC%E8%A9%9E%E9%A1%9E%E7%86%B5%E5%88%86%E6%9E%90_Zh.html) 後，以桌面版 Chrome 或 Edge 直接開啟即可使用，不需安裝。也可以選擇 **Code → Download ZIP**，解壓縮後開啟 HTML。寫作指紋只表示文本之間的相似程度，不能證明作者身分或是否使用 AI。讀取 PDF 檔需要網路連線。

使用手冊：[PDF](TXT_%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8A_%E4%B8%AD%E6%96%87.pdf) · [Word](TXT_%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8A_%E4%B8%AD%E6%96%87.docx)

## Authors

Chun-Chuen Yang（楊仲準）  
Magnetic and Energy Materials Laboratory, Department of Physics, National Central University, Taiwan  
國立中央大學物理學系 磁性與能源材料實驗室

[線上版 Online version](https://sites.google.com/view/magneticenergylab/%E5%85%AC%E7%94%A8%E7%A8%8B%E5%BC%8F/%E6%96%87%E6%9C%AC%E8%A9%9E%E9%A1%9E%E7%86%B5%E5%88%86%E6%9E%90) · [實驗室網站 Laboratory website](https://sites.google.com/view/magneticenergylab/)

## Acknowledgements

Supported by the National Science and Technology Council (NSTC), Taiwan, including grant NSTC 115-2112-M-008-019.

本程式之開發感謝國家科學及技術委員會（NSTC）卓越領航研究計畫「溶劑脫附輔助有序化奈米孔洞骨架結構：機制與性能提升」及專題研究計畫「高熵尖晶石氧化物之基礎物性、AI 輔助 EXAFS 局域結構分析與磁場調控電池應用研究」（計畫編號：NSTC 115-2112-M-008-019）之支持。
