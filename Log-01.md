從建置環境開始，先確定以下的工具都有了：

* 開發：Visual Studio Code
* 編譯：MinGW-w64
* 建置：CMake
* 版本控制：Git

目前在Windows環境開發，理論上也能用WSL編譯出以Linux為目標平台的執行檔，但之後需要搞出視窗的時候不確定會不會有問題。

Visual Studio Code需要裝的插件：
* C/C++
* CMake
* CMake Tools

接下來建立基本的目錄結構、main.cpp、必要的CMakeLists.txt，再自動生成一個launch.json就可以偵錯了。

剩餘的時間主要都是在找模擬器相關的資源，包含Game Boy的規格文件、boot ROM，還有參考其他人寫的教學、範例。思考一下程式架構，應該會先做MMU的基本功能跟CPU的暫存器。再來就是不得不花大量時間實作的CPU指令，為了避免跟之前一樣因為過程太無聊而棄坑，預計先做部分指令就好（boot ROM有使用到的部分）。

以下是我覺得可能有用的資源：
* [emudev.org](https://emudev.org)：選擇System Resources，去看Game Boy/Game Boy Color分類下的資源，幾乎都非常有用。
* [Specifications](problemkaputt.de/pandocs.htm#powerupsequence)：這是在下面的開源專案所寫的Wiki中找到的。
* [Dooskington/GameLad](https://github.com/Dooskington/GameLad)：程式碼不難懂的開源專案，它不是精確度最高的模擬器，但因為有寫Wiki對入門者有幫助。要注意Wiki中CPU Cycle的數字有錯（70244→70224）。
* [Complete Technical Reference](https://gekkio.fi/files/gb-docs/gbctr.pdf)：某個模擬器開發者大佬寫的文件，下面會提到。
* [Game Boy 的硬體設計與運作原理](https://hackmd.io/@RinHizakura/BJ6HoW29v)：少數的中文資源，其實是幾年前存的，以我目前的知識來說還看不懂。
* [https://daid.github.io/GBEmulatorShootout/](https://daid.github.io/GBEmulatorShootout/)：列舉著名的模擬器通過的測試ROM數量。

要注意的是，我對我所能找到的所有資源，都抱持懷疑的態度。有些資源雖然大部分沒有問題，卻有一些小錯誤（例如上面提到的Dooskington開源專案的Wiki）；或者是像著名的[Pan Docs](https://gbdev.io/pandocs/#cgb-registers)單純把資料收集起來，卻未經驗證也沒有附上來源。模擬器開發的圈子不大，而願意嚴謹驗證並記錄下來的就更少了。這就是為什麼我們需要尋找一些活躍的社群：
* [gbdev](https://discord.com/invite/RjJKA8wrD4)
* [emudev](https://discord.com/invite/7nuaqZ2)

加入這些社群主要的目的是我可以透過其他人的討論去交叉比對我所找到的資源之正確性，這邊特別提到幾個大佬：
* Liji：Sameboy的作者，精確度前幾名的模擬器。
* Gekkio：專注於硬體研究，也有寫很多測試ROM。他認為現在模擬器開發者需要處理許多edge cases，是基於對硬體行為不了解所做出的錯誤假設。樂於分享並記錄自己的研究發現，如果有更進一步的突破，對模擬器開發者會是一大福音。

有很多問題至今都還是無解的，至少目前是無法實作出一個與硬體邏輯完全相符的模擬器。好消息是，即使不做到這種程度也能運行大部分的遊戲。