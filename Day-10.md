把玩了一下SDL的基本功能後，接下來就是專注在實作PPU。其實我花了好幾天才看懂整個Game Boy的整個render過程，因為我在emudev看到的教學非常簡略，它的範例程式碼也非常難懂。我先列出一些後來真正有幫助到我的資料：
* [The Ultimate Game Boy Talk](https://youtu.be/HyzD8pNlpwI?t=1745)：講者用視覺化的方式詳述了整個PPU的的架構，另外它提到的pixel FIFO細節實際上有一些錯誤，但依然可以讓你了解大致流程。
* [GB ASM Tutorial](https://eldred.fr/gb-asm-tutorial/part1/tiles.html)：這個網站實際上是面向Game Boy程式開發而非模擬器開發，但Graphics的章節用圖解的方式非常簡單易懂，我看完後才稍微有一點頭緒。
* [Hacktix / GBEDG](https://github.com/Hacktix/GBEDG/blob/master/ppu/index.md)：讓我知道render整個畫面的流程怎麼細分到每個cycle，裡面唯一的小錯誤是sprite fetcher啟動時不應該清除background fetcher，但我還沒有實作到這個細節不清楚有什麼影響。

我極度建議在還不了解整個資料存取過程時，先一次性取得一整個frame的資料，成功畫出來以後再去考慮怎麼切分工作到不同的cycle。我之所以卡住了好幾天不知道怎麼實作，有很大的原因是我一開始就想實作pixel FIFO的機制。然而，在還不清楚一個frame的時間內究竟做了多少事情的情況下，去想像每個cycle要做哪些事是不切實際的。後來我釐清了render過程中會調用的一些暫存器到底對整個render過程有什麼影響，還用註解畫了一張圖：
```
            Layer Illustration

                    256 px (= 32 tiles)                1 tile = 8 px * 8 px
            ┌──────┬────┬──┬────────────────┐
            │      │   /|  │(wrapped around)│
            ├──────┘    |  └────────────────┤          If we want to find out which tile the current
            │      SCY  |                   │          pixel is located,
          2 │           |                   │
          5 │          \|                   │          Y = (SCY + LCD Y) % 256,
          6 │           ┼  ┌────────────────┼·······   X = (SCX + column index) % 256.
            │          /|  │ View Port      │      ·
          p │    LCD Y  |  │                │      ·   The coordinates above are calculated by pixels,
          x │          \|  │                │      ·   we have to divide it by the number of pixels of
            │           ┴  │← current line  │      ·   a tile's width (X) and height (Y) respectively.
            │              │                │      ·
            └──────────────┼────────────────┘      ·   In this case, a tile is 8 px * 8 px. Hence,
                           ·                       ·
                           ·························   Tile Map Index = (Y / 8) * 32 (tiles per row) + (X / 8).
```

目前我只實作了background layer，這已經足以讓我們顯示boot ROM的動畫。Window layer的架構跟background layer相同，你可以想像它疊在background layer之上，只是它們相對於LCD Viewport的位置不同，所以並不是完全重疊。這兩層都是32 * 32 = 1024個tile的大小，在更上層還有sprite layer，大小相當於一或兩個tile。

在連續的記憶體中，我們是把上圖中每一個8 * 8正方形的資料儲存在一起，這個單位為一個tile。所以在layer的示意圖中每個row雖然有256個pixel，但整個row的資料並不是一起儲存的。注意我們在存取資料時，實際上有兩層的對應關係：
1. Tile map對應至layer的位置：每個key對應到的是上面畫的layer中的一個小方格（單位為tile），value則是告訴你這個方格實際上是要使用哪個tile ID的資料。
2. Tile ID對應至實際的tile data：用上面計算的index去tile map取得tile ID後，再使用這個ID去實際的tile data的區間取得資料。

在讀取tile data時有一些值得注意的地方，通常你看到的教學會提到tile data的兩個區間：0x8000-0x8FFF或0x8800-0x97FF，怎麼看待這件事情？可以注意到這兩個區間是有重疊的，如果你計算這個區間的位址數量（0x97FF - 0x8000 + 1），再除以每個tile所需的byte數（結果為16，過程省略），可以得知我們實際上擁有384個tile。之所以要分成兩個區間，並用暫存器去控制，為的就是讓我們可以用一個byte的數值去對應到這384個tile。因為一個byte的最大值只有255，才必須用這種方式來達成。

如果我們選擇的區間是0x8800-0x97FF，那我們的ID實際上會被解讀成signed，這時-128會對應到0x8800、0會對應到0x9000、127會對應到0x97FF。雖然直接轉型很方便，但我選擇另一種實作方式：
```c++
adjusted_id = (tile_id + 128 * is_signed_index) % 256;
```

也就是調整我的unsigned ID對應的位置，讓0重新對應至0x8800。實際上效果一樣，我只是想避免強轉型。

到這還沒完呢，上面已經提過了一個tile需要16個byte，我們還得去計算現在這個pixel的資料到底在哪個byte中；實際上應該是「哪些」byte，這點去看編碼方式就懂了。一個pixel雖然只需要2個bit，但是這兩個bit是分別儲存在兩個連續的byte中。經過一番折騰後，總算是把取得一個background layer的邏輯完成了。