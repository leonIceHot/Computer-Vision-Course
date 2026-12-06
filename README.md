# Computer-Vision-Course
---------------------------------------------------------------------------------------------------------
# Editor Information
 - Ph.D. Student, Ching-Hung Wang (王清弘)
 - Graduate Institute, Prospective Technology of Electrical Engineering and Computer Science
 - National Chin-Yi University of Technology (NCUT)
 - Email: chwang@gm.student.ncut.edu.tw
---------------------------------------------------------------------------------------------------------

# 電腦視覺實驗教材
- 基於 OpenCV 5.x 核心框架 ＋ AI 輔助開發（Claude Code、OpenAI Codex、Google Antigravity）
> 在人工智慧技術快速演進的時代，電腦視覺（Computer Vision）作為機器感知真實世界的基石，是一門橫跨訊號處理、幾何數學、人工智慧與系統工程的綜合學科，其教學模式也正迎來前所未有的變革。回顧過去的電腦視覺課程，教學現場往往在「繁瑣的底層數學推導」與「零碎的語法除錯」之間掙扎，導致學生容易迷失於程式碼細節，而忽略了演算法背後的成像物理意義與幾何直覺；另一方面，在現代深度學習工具普及的背景下，許多學習者更面臨「只懂呼叫高階套件，卻缺乏底層影像處理直覺」，以及「演算法在實驗室表現優異，卻無法落地至真實產線」的雙重斷層。

> 為解決上述痛點，本實驗教材專為資訊工程學系「電腦視覺實作訓練課程（Computer Vision Practical Training Course）」量身打造，以最新世代的 OpenCV 5.x 作為貫穿全書的視覺運算核心，並串聯現代深度學習與部署生態系，同時將 Claude、Gemini 與 ChatGPT 三大生成式 AI 工具深度整合至教學與實驗流程中。我們旨在建立一種結合「AI 輔助程式開發（AI-Assisted Coding）」的現代教學模式，將學生從重複性的語法除錯中解放出來，引導其將心力專注於理解演算法的數學本質、系統架構設計、結果驗證與工程問題排查。

> 在內容規劃上，本實驗教材依循由淺入深的螺旋式學習路徑，引領學生從最底層的數位影像本質與像素矩陣出發，紮實掌握空間與頻率域等經典影像處理演算法的精髓；進而無縫銜接至現代深度學習視覺任務、3D 幾何空間感知與多模態基礎模型；最終跨足邊緣運算加速、MLOps 系統工程化部署，以及涵蓋智慧製造、智慧醫療、智慧交通與智慧場域的端到端產業專題實戰。透過理論、AI 協作與系統落地的緊密結合，本教材期許能協助學生弭平學術研究與產業應用之間的鴻溝，培養兼具底層直覺與工程落地能力的新世代電腦視覺人才。

---
## 零、課程大綱
### 電腦視覺實作訓練課程架構（CH0 – CH23）
* **貫穿核心**：OpenCV 5.x 視覺運算架構 ＋ 生成式 AI 輔助開發（Claude / Gemini / ChatGPT）
  * **第一階段：基礎入門與數位影像本質（CH0 – CH2）**
    * `CH0` OpenCV 基礎與影像繪製
    * `CH1` 數位影像
    * `CH2` 色彩空間
  * **第二階段：幾何與像素級基礎運算（CH3 – CH6）**
    * `CH3` 幾何轉換
    * `CH4` 影像算術與邏輯運算
    * `CH5` 閾值處理
    * `CH6` 形態學運算
  * **第三階段：從空間域轉換至頻率域（CH7 – CH11）**
    * `CH7` 空間域濾波與降噪
    * `CH8` 邊緣偵測與影像梯度
    * `CH9` 輪廓分析與形狀描述
    * `CH10` 頻率域濾波與正交轉換（含 2D DWT 小波轉換）
    * `CH11` 影像增強
  * **第四階段：深度學習與高階視覺辨識任務（CH12 – CH16）**
    * `CH12` 深度學習推論架構
    * `CH13` 影像分類（含 MONAI 醫學影像實戰）
    * `CH14` 物體偵測
    * `CH15` 影像分割（語意、實例、全景分割）
    * `CH16` 物體追蹤（SOT 與 MOT）
  * **第五階段：從 3D 幾何視覺到多模態模型（CH17 – CH20）**
    * `CH17` 相機建模、校正與雙目立體視覺
    * `CH18` 多視角幾何、運動恢復結構與單目深度估計
    * `CH19` 神經輻射場與現代 3D 場景重建
    * `CH20` 視覺基礎模型與多模態整合
  * **第六階段：視覺系統部署與工程化（CH21 – CH23）**
    * `CH21` 邊緣運算與推論效能優化
    * `CH22` 視覺系統部署與工程化
    * `CH23` 端到端產業專題實戰

---

## 一、 大學部課程章節總覽
> 本大學部實驗教材共包含 18 個核心實驗單元（CH0 – CH16），依循由淺入深的學習路徑設計，從 OpenCV 5.x 開發環境與數位影像底層結構出發，逐步涵蓋幾何變換、空間與頻率域經典演算法，最終銜接現代深度學習與高階視覺辨識任務。
* `CH0_OpenCV基礎`
* `CH0_影像繪製`
* `CH1_數位影像`
* `CH2_色彩空間`
* `CH3_幾何轉換`
* `CH4_影像算數與邏輯運算`
* `CH5_閾值處理`
* `CH6_形態學`
* `CH7_空間域濾波與降噪`
* `CH8_邊緣偵測與影像梯度`
* `CH9_輪廓分析與形狀描述`
* `CH10_頻率域濾波與正交轉換`
* `CH11_影像增強`
* `CH12_深度學習`
* `CH13_影像分類`
* `CH14_物體偵測`
* `CH15_影像分割`
* `CH16_物體追蹤`

---

## 二、 研究所課程章節總覽
>本研究所實驗教材共包含六個核心進階單元（CH17 – CH22）與一個端到端產業專題（CH23），內容從「三維幾何空間感知」、「神經場景表徵」與「多模態語意理解」等現代電腦視覺技術切入，一路延伸至「邊緣推論加速」與「視覺系統工程化」的實務應用。課程延續大學部 2D 影像處理與深度學習的實作基礎，培養研究生獨立進行學術研究與高階視覺系統開發完整的能力。
* `CH17_相機建模、校正與雙目立體視覺`
* `CH18_多視角幾何、運動恢復結構與深度估計`
* `CH19_神經輻射場與現代 3D 場景重建`
* `CH20_視覺基礎模型與多模態整合`
* `CH21_邊緣運算與推論效能優化`
* `CH22_視覺系統部署與工程化`
* `CH23_端到端產業專題實戰`

## 三、 教材架構
> 本實驗教材以 OpenCV 5.x 作為貫穿核心實作工具，從最底層的像素矩陣出發，循序漸進地涵蓋經典數位影像處理、現代深度學習、3D 幾何與多模態基礎模型，最終延伸至邊緣運算加速、MLOps 系統工程化與跨領域產業專題，共計 25 個單元（CH0 – CH23）的螺旋式學習路徑，系統性劃分為以下六大教學階段

```mermaid
flowchart TD
    Core["貫穿主軸：OpenCV 5.x 核心框架 ＋ AI 輔助開發（Claude / Gemini / ChatGPT）"]

    subgraph Track1 ["基礎與 2D 視覺核心（CH0 – CH16）"]
        direction LR
        S1["第一階段：基礎入門與數位影像本質<br/>（CH0 – CH2）<br/>環境與繪圖 · 取樣量化 · 色彩空間"]
        S2["第二階段：幾何與像素級基礎運算<br/>（CH3 – CH6）<br/>幾何轉換 · 算術運算 · 閾值 · 形態學"]
        S3["第三階段：從空間域轉換至頻率域<br/>（CH7 – CH11）<br/>空間域 · 邊緣 · 輪廓 · 頻率域 · 增強"]
        S4["第四階段：深度學習與高階視覺辨識<br/>（CH12 – CH16）<br/>DNN · 分類 · 偵測 · 分割 · 追蹤"]
        S1 --> S2 --> S3 --> S4
    end

    subgraph Track2 ["進階 3D、多模態與工程落地（CH17 – CH23）"]
        direction LR
        S5["第五階段：從 3D 幾何視覺到多模態模型（CH17 – CH20）<br/>相機校正 · 深度估計 · 場景重建 · 多模態"]
        S6["第六階段：視覺系統部署與工程化（CH21 – CH23）<br/>邊緣運算 · MLOps · 產業專題"]
        S5 --> S6
    end

    Core -.-> Track1
    Track1 --> Track2
```

### 第一階段：基礎入門與數位影像本質（CH0 – CH2）
> 建立開發環境、AI 協作工作流與資料結構認知，理解電腦如何「看見」、量化並儲存視覺資訊。

* **CH0_OpenCV 基礎 & CH0_影像繪製**：完成 OpenCV 5.x 環境配置並建立生成式 AI 輔助開發與除錯工作流；熟悉影像與視訊基本 I/O 讀寫、GUI 視窗事件迴圈，以及基本幾何圖元（線條、矩形、圓形、多邊形）與文字標註繪製，作為後續演算法結果視覺化的基礎。
  
* **CH1_數位影像**：從連續光訊號的數位化切入，探討取樣（Sampling）與量化（Quantization）、空間解析度與位元深度對影像品質的影響；解析像素矩陣結構（NumPy ndarray 與底層 Mat 記憶體佈局）及常見影像類型（二值影像、灰階影像、彩色影像與含透明度通道的 RGBA 影像），並比較未壓縮（BMP）、無損壓縮（PNG）、有損壓縮（JPEG）與高動態範圍（TIFF）等檔案格式特性。
  
* **CH2_色彩空間**：解析人眼視覺感知與硬體顯示模型差異，釐清 OpenCV 預設 BGR 與主流視覺生態系（RGB）的通道順序轉換，實作 BGR、RGB、HSV、Lab、YCbCr 等色彩空間轉換，並應用於特定顏色物件提取（色彩範圍遮罩）與光照不變性處理。

---

### 第二階段：幾何與像素級基礎運算（CH3 – CH6）
> 針對單張或多張影像進行空間座標變換、像素算術與集合邏輯操作，奠定後續影像分析的前處理基礎。

* **CH3_幾何轉換**：涵蓋仿射變換（Affine Transformation：平移、旋轉、縮放、錯切）、透視變換（Perspective Transformation / Homography）與影像插值演算法（最近鄰、雙線性、雙三次插值）。
  
* **CH4_影像算術與邏輯運算**：實作影像加減乘除（探討飽和運算與溢位處理）、Alpha 混合（Blending）、位元邏輯運算（AND、OR、XOR、NOT）以及 ROI（感興趣區域）遮罩（Masking）合成技術。
 
* **CH5_閾值處理**：從全域固定閾值（Global Thresholding）、Otsu 大津演算法（自動尋找最佳雙峰閾值），進階至自適應局部閾值（Adaptive Thresholding）以克服不均勻光照問題，並可結合色彩範圍閾值（inRange）進行目標提取。
 
* **CH6_形態學**：基於集合論與結構元素（Structuring Element）的二值與灰階影像處理，包含侵蝕（Erosion）、膨脹（Dilation）、開運算（Opening）、閉運算（Closing）、形態學梯度（Gradient）、頂帽（Top-hat）與黑帽（Black-hat）運算，用於去除雜訊與修補物件輪廓。

---

### 第三階段：從空間域轉換至頻率域（CH7 – CH11）
> 進入經典影像處理核心，學習濾波降噪、邊緣輪廓分析、頻譜轉換與影像增強技術。

* **CH7_空間域濾波與降噪**：探討卷積（Convolution）與相關（Correlation）運算，實作線性濾波（均值、高斯模糊）與非線性濾波（中值濾波去除椒鹽雜訊、雙邊濾波 Bilateral Filter 保留邊緣細節），並搭配 PSNR 與 SSIM 指標定量評估降噪品質。

* **CH8_邊緣偵測與影像梯度**：計算一階與二階空間導數，實作 Sobel、Scharr、Laplacian 運算子，並深入拆解 Canny 邊緣偵測器的多階段流程（高斯平滑、梯度計算、非極大值抑制 NMS、雙閾值滯後追蹤）。

* **CH9_輪廓分析與形狀描述**：提取連通區域與階層輪廓，計算幾何特徵（面積、周長、質心、外接矩形、最小外接圓、凸包 Convex Hull）以及影像矩（Image Moments 與 Hu 不變矩），以進行形狀比對。

* **CH10_頻率域濾波與正交轉換**：透過二維離散傅立葉轉換（2D DFT / FFT）將影像從空間域轉換至頻率域，設計低通、高通、帶通與帶阻濾波器（處理週期性雜訊）；進一步介紹離散餘弦轉換（DCT）與二維離散小波轉換（2D DWT），理解多解析度分析（LL / LH / HL / HH 子帶分解）與空間-頻率局部化特性。

* **CH11_影像增強**：綜合空間域與頻率域方法改善影像視覺對比度、細節清晰度與動態範圍，包含伽瑪校正（Gamma Correction）、直方圖等化（Histogram Equalization）、限制對比度自適應直方圖等化（CLAHE），以及銳化濾波（Unsharp Masking）或同態濾波（Homomorphic Filtering）等進階增強技術。

---

### 第四階段：深度學習與高階視覺辨識（CH12 – CH16）
> 銜接現代 AI 視覺辨識技術，利用 OpenCV 5.x 整合 ONNX 與 PyTorch 生態系，涵蓋高效能模型推論與端到端訓練流程，全面掌握現代電腦視覺的核心應用。

* **CH12_深度學習**：掌握 OpenCV dnn 模組架構，學習載入 ONNX 與 PyTorch 匯出模型，進行影像前處理（blobFromImage）、硬體後端加速（CUDA）與推論效能優化。
  
* **CH13_影像分類**：介紹主流分類骨幹網路與遷移學習概念，並以醫學影像（如 X 光、眼底鏡、病理切片）為實戰案例；針對低對比度與背景雜訊特性，結合 ROI 自動裁切與 CLAHE 增強，封裝至醫療深度學習框架 MONAI 進行訓練，最後透過臨床評估指標（混淆矩陣、敏感度/特異度、ROC/AUC）完成端到端分類實驗。
  
* **CH14_物體偵測**：解析並實作基於錨點（Anchor-based）、無錨點（Anchor-free）至端到端架構（如 YOLO 系列、DETR 系列），掌握邊界框視覺化、後處理機制（如非極大值抑制 NMS）與偵測評估指標（IoU、mAP）。
  
* **CH15_影像分割**：從傳統分水嶺演算法（Watershed）與 GrabCut 互動式前景提取切入，進一步延伸至深度學習像素級分割，涵蓋語意分割（Semantic Segmentation）、實例分割（Instance Segmentation），以及整合「背景區域（Stuff）」與「獨立物件（Things）」的全景分割（Panoptic Segmentation）實作與指標評估（IoU、Dice）。
  
* **CH16_物體追蹤**：從單目標追蹤（傳統光流法如 Lucas-Kanade、卡爾曼濾波器狀態預測與 OpenCV Tracker API）出發，進一步結合偵測器延伸至現代多目標追蹤（MOT，如 ByteTrack / DeepSORT 概念），實現動態視訊追蹤。

---

### 第五階段：從 3D 幾何視覺到多模態模型（CH17 – CH20）
> 從二維平面跨足三維空間感知，以 OpenCV 幾何運算為核心並串聯現代 3D 與多模態生態系，完整涵蓋傳統多視角幾何、學習式深度估計與神經場景表徵，進而銜接視覺基礎模型與跨模態語意理解，建立兼具空間幾何精度與開放式語意泛化能力的進階視覺知識體系。

* **CH17_相機建模、校正與雙目立體視覺**：探討三維幾何表徵、針孔相機模型、內外參數矩陣與鏡頭畸變校正（張正友校正法）；實作特徵點匹配（ORB / SIFT）、單應性變換（Homography）全景影像拼接，以及基於極線幾何（Epipolar Geometry）與立體校正（Stereo Rectification）的雙目立體視覺視差圖與深度估計。
  
* **CH18_多視角幾何、運動恢復結構與深度估計**：由雙目視覺擴展至多視角幾何與學習式 3D 感知，涵蓋單視角量測（Single View Metrology）、PnP 姿態估計與運動恢復結構（Structure from Motion, SfM 與 Bundle Adjustment）的稀疏點雲重建；並導入深度學習深度估計方法（如單目與多視角深度估計，探討相對深度與尺度模糊問題），突破傳統立體視覺對硬體基線與表面紋理的限制。
  
* **CH19_神經輻射場與現代 3D 場景重建**：探討三維空間表徵從傳統顯式幾何到現代可微渲染的演進，涵蓋 3D 點雲處理與配準（如 ICP 演算法與視覺化）、神經輻射場（NeRF）的體積渲染原理，以及結合 SfM 姿態的 3D 高斯潑濺（3D Gaussian Splatting）即時新視角合成（Novel View Synthesis）實作。
  
* **CH20_視覺基礎模型與多模態整合**：從幾何重建邁向跨模態語意理解，介紹自監督視覺表徵（如 DINOv2）與圖文對齊機制（如 CLIP），學習將 OpenCV 影像前後處理與現代視覺基礎模型（Vision Foundation Models）無縫串接；實作零樣本萬物分割（SAM / SAM 2）、開放詞彙物體偵測（如 Grounding DINO / YOLO-World）與視覺語言模型（VLM），透過文字提示（Prompt）建構自動化影像理解與半自動標註管線。

---

### 第六階段: 視覺系統部署與工程化 （CH21 – CH23）
> 跨越實驗室演算法驗證與實際產線落地之間的效能與工程鴻溝，從底層異質硬體加速到高併發 MLOps 部署，全面掌握產業級 AI 視覺系統的開發與維運實務。整合前五階段的傳統影像處理、深度學習推論、3D 視覺與多模態技術，針對多元產業場景，完成從需求定義、演算法串接、效能調校到介面封裝的端到端（End-to-End）專案開發。

* **CH21_邊緣運算與推論效能優化**：聚焦於電腦視覺模型在邊緣端落地時所面臨的即時性與低延遲挑戰，突破硬體算力與記憶體瓶頸。課程涵蓋模型精度轉換與低位元量化技術（從 FP32 降至 FP16 / INT8 / INT4，探討訓練後量化 PTQ 概念），並深入整合 ONNX Runtime、TensorRT 與 LiteRT 等跨硬體推論引擎，發揮 CPU、GPU 與 NPU 的異質運算效能；同時實作多執行緒非同步視訊串流管線與記憶體零拷貝（Zero-Copy）調校，消除 I/O 等待延遲，打造兼顧辨識精度與高幀率（FPS）的即時推論核心。
  
* **CH22_視覺系統部署與工程化**：聚焦於從「演算法原型」邁向「正式產線服務」的工程實務，建立完整的 MLOps（機器學習維運）生命週期思維。課程涵蓋程式碼、影像資料集與模型權重的三維度版本控管（Git / DVC / MLflow）以確保實驗可重現性，並建構持續整合、持續訓練與持續部署（CI / CT / CD）自動化管線；在推論服務面，導入專用推論伺服器（如 Triton）與動態批次處理（Dynamic Batching）以提升高併發吞吐量，結合 Docker 容器化、線上效能與視覺資料漂移（Data Drift）監控，打造「異常樣本回流 → 再訓練 → 灰度發布」的資料閉環；同時介紹大規模情境下的分散式資料處理（Ray / Spark）與 Kubernetes GPU 資源排程概念，確保視覺服務具備高可用性與擴展能力。
  
* **CH23_端到端產業專題實戰**：綜合運用傳統影像處理、深度學習、3D／多模態視覺與邊緣部署技術，完成完整系統開發（如智慧製造 AOI 瑕疵檢測、智慧交通即時車流與車牌辨識、3D 尺寸量測，或醫療影像輔助判讀系統），涵蓋 API 服務封裝、例外容錯處理、延遲與精度基準測試，以及即時監控儀表板視覺化。

---

## 四、 實驗單元編排規範

為確保各章節檔案（建議採用 Jupyter Notebook `.ipynb` 格式）具備高度一致性與教學成效，每個實驗單元皆遵循以下標準結構：

| 單元區塊 | 教學目標與內容規範 |
| :--- | :--- |
| **1. 實驗目標 (Objectives)** | 條列本單元結束後學生應掌握的數學概念與 OpenCV 函式庫操作能力。 |
| **2. 核心理論與數學模型 (Theory)** | 精簡扼要推導核心公式（對照參考書目章節），搭配訊號與矩陣示意說明。 |
| **3. OpenCV 5.x 核心 API 解析** | 列出關鍵函式簽章（Signature）、參數意義、資料型別限制（如 `uint8` 與 `float32` 轉換陷阱）及版本更新注意事項。 |
| **4. 漸進式實作範例 (Guided Lab)** | 提供完整可執行的 Python 程式碼，包含標準測試影像載入、演算法執行與並列對比視覺化（Matplotlib / OpenCV GUI）。 |
| **5. 動手挑戰與參數調校 (Challenges)** | 設計 2–3 個開放式實作任務（例如：在強雜訊下調整 Canny 雙閾值，或結合形態學解決黏連物體計數），培養解決實際問題的能力。 |

---

## 五、 教學環境配置建議

* **程式語言**：Python 3.10 或以上版本
* **核心套件**：
  * `opencv-python` / `opencv-contrib-python` (5.x 版本)
  * `numpy`
  * `matplotlib`
  * `scipy`
  * `onnxruntime`
* **開發工具**：
  * `JupyterLab`
  * `VS Code`
  * `PyCharm`

---

## 六、 實用與參考資源

### 線上官方資源
* 📖 [OpenCV 5.0 官方文檔](https://docs.opencv.org/5.0)
* 📖 [Ultralytics YOLO 官方文檔](https://docs.ultralytics.com/models)
* 📖 [LiteRT 官方文檔](https://developers.google.com/edge/litert)

### 參考書目 
#### Computer Vision and Image Processing
1. The Image Processing Handbook, 7th Edition (2016)
2. Rafael C. Gonzalez, Richard E. Woods (2017). *Digital Image Processing* (4th ed.). Pearson FT Press.
3. Davies, E. R. (2017). *Computer Vision: Principles, Algorithms, Applications, Learning* (5th ed.). Academic Press.
4. Tyagi, V. (2018). Understanding Digital Image Processing. Boca Raton: CRC Press.
5. Illustrated Handbook of Digital Image Processing (2019)
6. Tyler, Christopher W. (2019). *Computer Vision: From Surfaces to 3D Objects*. CRC Press.
7. Distante, A., Distante, C., Distante, W., & Wheeler. (2020). Handbook of image processing and computer vision (Vol. 432).  Gemany: Springer International Publishing.
   - [Volume 1 From Energy to Image](https://link.springer.com/book/10.1007/978-3-030-38148-6) 
   - [Volume 2 From Image to Pattern](https://link.springer.com/book/10.1007/978-3-030-42374-2) 
   - [Volume 3 From Pattern to Object](https://link.springer.com/book/10.1007/978-3-030-42378-0)
8. Thiruvathukal, G. K., Lu, Y. H., Kim, J., Chen, Y., & Chen, B. (2022). Low-power computer vision: improve the efficiency  of artificial intelligence.
9. Szeliski, R. (2022). [Computer Vision: Algorithms and Applications (2nd ed.)](https://link.springer.com/book/10.1007/978-3-030-34372-9). Springer.
10. Zhang, Y. J. (2022). *2-D Computer Vision: Principles, Algorithms and Applications*. World Scientific Pub.
11. Zhang, Y. J. (2023). [3-D Computer Vision: Principles, Algorithms and Applications](https://link.springer.com/book/10.1007/978-981-19-7580-6). Springer.
12. Zhang, Y. J. (2024). [3D Computer Vision: Foundations and Advanced Methodologies](https://link.springer.com/book/10.1007/978-981-19-7603-2). Singapore: Springer.
13. Torralba, A., Isola, P., & Freeman, W. T. (2024). [Foundations of Computer Vision](https://visionbook.mit.edu/). MIT Press.    
14. Neural Network Computer Vision with Opencv 5: Build Computer Vision Solutions Using Python and Dnn Module (2024)
15. Digital Image Processing Using Python: A comprehensive guide to the fundamentals of digital image processing (2025)
16. Mastering Computer Vision with PyTorch 2.0: Discover, Design, and Build Cutting-Edge High-Performance Computer Vision Solutions with PyTorch 2.0 and Deep Learning Techniques (2025)
17. Nixon, M., & Aguado, A. S. (2025). *Feature Extraction and Image Processing for Computer Vision* (5th ed.). Academic Press.
18. Digital Image Processing and Analysis: Digital Image Enhancement, Restoration and Compression (4th ed.) (2025)
19. Image Processing and Computer Vision Masterclass with Python: Learn advanced image processing techniques, computer vision fundamentals, and applications (2025)
20. Hands-On Image Processing and Computer Vision with Python: From image processing fundamentals to modern computer vision and generative AI, 2/e (Paperback) (2026)
21. Learning OpenCV 5 Computer Vision with Python - Fourth Edition (2026)
22. Azimi-Sadjadi, M. R. (2026). [Digital Image Processing: Theory, Practice, and AI Applications](https://onlinelibrary.wiley.com/doi/book/10.1002/9781394240470). John Wiley & Sons.

#### MLOps
1. Practical MLOps: Operationalizing Machine Learning Models (2021)
2. Introducing Mlops: How to Scale Machine Learning in the Enterprise (2021)
3. Engineering MLOps Rapidly build, test, and manage production-ready machine learning life cycles at scale (2021)
4. Designing Machine Learning Systems: An Iterative Process for Production-Ready Applications (2023)
5. Mastering MLOps Architecture: From Code to Deployment: Manage the Production Cycle of Continual Learning ML Models with MLOps (2024)
6. Implementing MLOps in the Enterprise A Production-First Approach (2024)
7. Machine Learning Production Systems: Engineering Machine Learning Models and Pipelines (2024)
8. Machine Learning Platform Engineering Build an internal developer platform for ML and AI systems (2026)

#### Machine Learning Systems
1. [Machine Learning Systems: Foundations, Scaling, Agentic AI, and Physical AI](https://github.com/harvard-edge/cs249r_book)
2. Vijay Janapa Reddi (2026). [Introduction to Machine Learning Systems](https://mlsysbook.ai/vol1/). The MIT Press
3. Vijay Janapa Reddi (2027). [Scaling Machine Learning Systems](https://mlsysbook.ai/vol2/). The MIT Press

#### Journal
##### Deep Learning
1. Liu, X., Zhang, C., Huang, F., Xia, S., Wang, G., & Zhang, L. (2025). Vision mamba: A comprehensive survey and taxonomy. IEEE Transactions on Neural Networks and Learning Systems.
2. Papa, L., Russo, P., Amerini, I., & Zhou, L. (2024). A survey on efficient vision transformers: algorithms, techniques, and performance benchmarking. IEEE transactions on pattern analysis and machine intelligence, 46(12), 7682-7700.
3. Han, K., Wang, Y., Chen, H., Chen, X., Guo, J., Liu, Z., ... & Tao, D. (2022). A survey on vision transformer. IEEE transactions on pattern analysis and machine intelligence, 45(1), 87-110.

##### Object Detection
1. Murat, A. A., & Kiran, M. S. (2025). A comprehensive review on YOLO versions for object detection. Engineering Science and Technology, an International Journal, 70, 102161.
2. Miri Rekavandi, A., Rashidi, S., Boussaid, F., Hoefs, S., Akbas, E., & Bennamoun, M. (2025). Transformers in small object detection: A benchmark and survey of state-of-the-art. ACM Computing Surveys, 58(3), 1-33.
3. Sapkota, R., Flores-Calero, M., Qureshi, R., Badgujar, C., Nepal, U., Poulose, A., ... & Karkee, M. (2025). YOLO advances to its genesis: A decadal and comprehensive review of the You Only Look Once (YOLO) series. Artificial Intelligence Review, 58(9), 274.
4. Sun, Y., Sun, Z., & Chen, W. (2024). The evolution of object detection methods. Engineering Applications of Artificial Intelligence, 133, 108458.
5. Zou, Z., Chen, K., Shi, Z., Guo, Y., & Ye, J. (2023). Object detection in 20 years: A survey. Proceedings of the IEEE, 111(3), 257-276.
    


