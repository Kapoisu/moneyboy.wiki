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

剩餘的時間主要都是在找模擬器相關的資源，包含Game Boy的規格文件、開機ROM，還有參考其他人寫的教學、範例。思考一下程式架構，應該會先做MMU的基本功能跟CPU的暫存器。再來就是不得不花大量時間實作的CPU指令，為了避免跟之前一樣因為過程太無聊而棄坑，預計先做部分指令就好（開機ROM有使用到的部分）。