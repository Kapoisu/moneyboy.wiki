陸續又找了幾天的資料才繼續做，整理完資料以後大概只有[Complete Technical Reference](https://gekkio.fi/files/gb-docs/gbctr.pdf)裡面有把指令細分到每個M-cycle做了什麼，雖然並不是每個指令都有，但是沒有列出的大多是沒有存取記憶體的指令，對模擬的結果影響應該不是很大。這份文件裡面還有提到Gameboy CPU的fetch/execute重疊機制，簡單來說就是fetch會在上一個指令的最後一個M-cycle就執行，似乎是可以增加效率。我弄了一個簡單的CPU迴圈有把這個機制做出來，目前來說還不清楚如果不把這個模擬出來會不會有重大的影響。

指令實做的部分，用一長串switch cases或是map都可以，map的好處大概是可以抽換（雖然我不覺得我以後會想再實做別的指令集）。實作的程式碼本來放在CPU物件裡，但寫到一半的時候開始覺得CPU之後一定會做超多事情，為了避免我的視野內出現太多東西，拆出一個Decoder物件專門寫指令邏輯；其實也不一定要物件就是了，用free function也可以。由於我現在要把一個指令切分成多個步驟，所以也定義了一個Instruction物件快取在CPU內，再配合迴圈內的m_cycle計數器，這樣每次進迴圈時都能知道接下來要做什麼。

儲存指令步驟的結構倒是修改了許多次，一開始是用容器裝數個callable object，但後來發現這樣做有一點缺陷。首先每個指令一定都有fetch opcode這個步驟（需要一個M-cycle），為了避免我要一直重複這行程式碼，fetch的動作我是寫在CPU迴圈內，而不是存在各個opcode對應的容器內。實際上每個指令幾乎都存在一個M-cycle是沒有做事的，因為CPU一個M-cycle內只能執行一次記憶體存取，理論上是最後一個M-cycle閒下來讓CPU可以去讀下一個指令的opcode，然而容器中還是必須存在一個空的物件避免調用失敗。為了避免浪費空間我做了一些調整：放棄使用容器，改成每個指令都調用同一個函數，再傳入當前cycle計數去決定要做什麼。

暫存器的結構我也是反覆思考，重構了不少次。一開始為了讓我可以存取最小單位的資料（1-byte），我把stack pointer跟program counter以外的暫存器都設定成std::uint8_t。後來實作到一半發現實在太難用了，因為常碰到一些指令需要以2-byte為單位做計算，這時候我必須用函數先合成一個std::uint16_t，做完計算還要分裂再分別存到原本的std::uint8_t。我想了很久後決定實作一個PairedRegister類別，內部資料以std::uint16_t儲存，用setter跟getter去存取高位元跟低位元。在處理1-byte資料時雖然不像之前可以用.b、.c這樣去存取，但還勉強可以接受；重要的是處理2-byte資料時便利性大幅提升，因為可以自定義很多運算子，包含++、--、=、std::uint16()等等。

Flag暫存器我也做了額外處理，因為所有的指令都不會以1-byte資料的形式使用它，只會存取某些位元，而且我原本的Registers是struct，全是公開成員，另外定義一個FlagRegister class可以保持Flag的invariant。最後再用operator[]配合bitset、enum class來存取特定flag，成果簡直妙不可言。

於是暫存器最終的架構如下：
```c++
struct Registers {
    FlagRegister f;
    std::uint8_t a;
    PairedRegister bc;
    PairedRegister de;
    PairedRegister hl;
    PairedRegister sp;
    std::uint16_t program_counter;
};
```
不知道以後會不會再修改，目前來說很滿意了。