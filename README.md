# 《青木流眼療書》（日本眼科寫本，千葉大學附屬圖書館亥鼻分館，國書 300054624） / Aoki-ryū ganryōsho — An Illustrated Japanese Manuscript on Eye Diseases (Chiba 55254)

《青木流眼療書》是日本眼科寫本。千葉大學附屬圖書館亥鼻分館藏本將紅、黑兩色的眼圖置於文字上方，用圖中著色的位置與形狀區分眼部病象。書末有記述傳承的文字，另面列有《銀海精微》《眼科新書》等書名，可供研究近世日本眼科圖像、醫學用語與醫書流傳。

一冊 29 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Aoki-ryū ganryōsho is an illustrated Japanese manuscript on eye diseases held at Chiba University Library. Red and black drawings above the text distinguish changes in the appearance of the eye. A closing account of transmission faces a list of titles including Yinhai jingwei and Ganka shinsho. This copy offers evidence for the study of ophthalmic illustration, medical vocabulary and the circulation of medical books in Japan.

All 29 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054624-aoki-ryu-ganryosho/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054624) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054624/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054624-aoki-ryu-ganryosho)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

千葉大學附屬圖書館亥鼻分館藏 DIG-CBUL-10224，函號 55254。全冊 29 幅。001 為攝影卡，002 為封面，029 為封底，三幅只記[幅註](frames.tsv)。正文與圖說自 003 左面起，028 右面記述傳承，左面封底裏另有三欄異筆墨書。

先右面 R，再左面 L。每面由右至左，欄內由上而下。同欄分段以全形空格隔開。〔 〕標小字及夾注，雙行作〔右｜左〕。〖 〗為暫讀，□ 為未辨。保留漢字、假名及句點。 獨立版面觀察共 325 欄，每圖下的小字合計一欄。逐欄文字在 012 左面、013 兩面、014 右面的部分圖說將兩小行合為一組，餘行另列，因此增加九個文字欄。閱讀 PDF、reading.txt、continuous.txt 和逐欄本均收 003–028 共 26 幅、334 欄，保留圖說及細字，不補現代標點。continuous.txt 每欄一行，PDF 長幅可分頁，頁首連回原圖。

[轉列紀錄](column-transfer.tsv) 記錄 028L01–028L03 的編排沿革。初錄將讀稿 A 幅註已錄的墨書轉列三欄，未添字，兩版均保留三欄。同一處上下兩段歸入同一欄。校讀時只在比對階段把讀稿 B 的圖說分行對齊圖欄，保留原讀稿。 Line groups from the second reading were aligned only for comparison.

按幅號、面別及 observed_index，可在[欄位對照](column-regions.tsv) 與[版面索引](regions.tsv) 間查找。全冊共 696 個區塊。圖、圖下細字、印記及破損另框，部分區域重疊。004 左面近縫的眼圖下方只見透背，未另編文字欄。

[眼圖索引](image-index.tsv) 逐圖記錄 33 張眼圖。n 為三位幅號，side 為 R 或 L，figure_in_view 從每幅的 1 起算，先右面後左面，面內由右至左。layout_column 是原版面欄，text_units 是文字欄，兩欄相接用「+」分隔。將各文字欄號分別接在幅號後可查逐欄本，004 左面近縫的圖無同欄實字，故填「-」。bbox_xywh_view_px 為 [x,y,寬,高]，以該幅縮圖左上角為原點，單位為像素。圖所在幅均為 2600 × 1830，換算館藏影像時請按各軸實際尺寸分別縮放。appearance 記錄目視紅、黑、留白與線條形狀，色彩依數位影像所見，未校色，亦不據以判定病名。未收錄館方圖檔。

The illustration index lists 33 drawings. Within each frame the sequence starts at 1 on the right, then continues on the left. Use layout_column for the observed column and prefix each text_units value with n for a transcription ID. A plus sign separates two transcription units. The uncaptioned drawing on 004L has a dash. The rectangle gives x, y, width and height in pixels from the top left of the 2600 × 1830 view. Scale each axis to the actual image dimensions. The notes describe visible shapes and colours without colour calibration or diagnosis. No image files are included.

第 003 画像の左面から第 028 画像の左面までを収めました。右面から左面へ、各面では右から左へ、各行は上から下へ読みます。図の下にある細字を通読用の本文にも残しました。裏表紙の内側にある別筆の書き込みは三行に整理しました。

Both editions include all 334 columns on frames 003–028. Read the right side first, then the left, moving right to left and top to bottom. The layout records 325 columns. Nine captions across 012L, 013R, 013L and 014R each correspond to two transcription units. The reading text retains small characters and paired notes. The three columns on the inside back cover (028L01–028L03) were transferred from the frame note in the first AI reading without adding characters. The transfer table records this arrangement. Each PDF page links to its source. Join the region tables on frame, side and observed_index.

本書僅供歷史研究，不提供醫療建議。For historical research only. This edition provides no medical advice.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 206 段欄內成對的〔 〕，包括小標題、夾注及小字。雙行小註中的分隔符號照錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Paired notes retain their separator. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 32 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 31 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054624-aoki-ryu-ganryosho/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。按右面、左面和直欄記錄漢字、片假名、句點與細注。同欄分段以全形空格分隔。眼圖位置另記，圖像本身請對照館方原件。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The transcription follows vertical columns on the right and left sides of each opening, retaining kanji, katakana, punctuation and small annotations. Ideographic spaces separate entries in a column. Locations of eye drawings are noted. Consult the library images for the illustrations.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館 DIG-CBUL-10224，函號 55254。影像 002 為封面，028 左面另列書名。館目未署撰者及抄寫年月，卷末所述傳承依原件照錄，尚未考證。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10224, shelf number 55254. Image 002 shows the cover. The left side of image 028 lists other titles. The catalogue gives no author or copying date. The closing account of transmission has not been independently verified.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《青木流眼療書》（日本眼科寫本，千葉大學附屬圖書館亥鼻分館，國書 300054624） / Aoki-ryū ganryōsho — An Illustrated Japanese Manuscript on Eye Diseases (Chiba 55254)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054624-aoki-ryu-ganryosho/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054624-aoki-ryu-ganryosho/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
