從之前開始，我一直有學習Golang，前兩年看到這條影片我覺得很不錯：[https://www.youtube.com/watch?v=8uiZC0l4Ajw](https://www.youtube.com/watch?v=8uiZC0l4Ajw)

![Video Screenshot](./IMAGES/2bc232cf646d0f74967fcc2c846ce8e24756cc7e.png "Video Screenshot")

僅僅只有短短的 1小時 但是講得很通俗易懂，也可能是我有其他的編程語言基礎。

如C、Python、Javascript等。

簡單的語法我不想在此文重複，但是因爲我用的技術棧太多太複雜，有時候會忘記一些Golang的核心方法使用，如：Goroutine、Interface、Mutex、參數傳遞互相影響(副本與指針)，所以我會重新翻看這個視頻，他講得太好了。

但是每次看下來，時間成本卻上去了，所以我在此文記錄一下一些核心要點，也方便學習Golang的來訪初學者當筆記查。

言簡意駭來説，Goroutine很像js的callback，Interface更像是一種"技術規格聲明"，層層嵌套，而不是特別像python的類(struct像是生命json，只有其下帶的func像class)，Mutex很像是系統彈窗"該文件已被占用/保護"...等

---

## 正文

### Array 字符串對應數字跳躍(少了一個index)和輸出問題

```go
package main

import "fmt"

fun main(){
    var myString = "résumé"
    var indexed = myString[0]
    fmt.Printf("%v, %T\n", indexed, indexed)
    for i, v := range myString{
        fmt.Println(i, v)
    }
}

// 輸出：
// 114, uint8
// 0 114
// 1 233
// 3 115
// 4 117
// 5 109
// 6 233
```

可能你會疑惑，`index[2]` 去哪了？？并且直接要求它打印 `index[1]` 又不是xxx了

這是因爲 `é` ，**這是一個特殊字，就像是中文一個字在計算機内會占據 2Byte 一樣**

而golang的數組存儲字符串(String)時，是 Byte 序列，這裡使用 UTF-8 編碼，如下圖

![](C:\\Users\\Administrator\\AppData\\Roaming\\marktext\\images\\642945c343d08aa48d27794eedad830146260c97.png)

這裡有兩個不同的概念：

- `myString[index]`：按照 Byte（字節）索引，返回一個 `byte`，即 `uint8`。

- `range myString`：按照 UTF-8 解碼，逐個遍歷 Unicode 碼點（Rune），返回的是該字符起始位置的 Byte 索引和 Rune 值。

所以看下面這個表：

*`é` 的 Unicode 碼點是 U+00E9，十進制 233；UTF-8 HEX 是 C3 A9*

| 字符 | UTF-8 Byte | Byte 索引 | Unicode 碼點（十進制） |
| ---- | ---------- | --------- | ---------------------- |
| r    | 72         | 0         | 114                    |
| é    | C3 A9      | 1、2      | 233                    |
| s    | 73         | 3         | 115                    |
| u    | 75         | 4         | 117                    |
| m    | 6D         | 5         | 109                    |
| é    | C3 A9      | 6、7      | 233                    |

其他字符ASCII取一個位置就可以存完，但是特數字(如中文字)需要兩個位置才能存完(注意：UTF-8 中常見中文通常佔 3 Byte)。

所以golang的數組拿走了兩個位置，用於存儲這個字。於是，它們單獨拿出來都對不上號，必須兩個位置數字組合起來，也就是「233」才能正確表達(記錄)這個字。

而 `len(myString)` 會返回byte長度，也就是: `8` ，而非 `6` (len()返回的是Byte數量，你可以理解成人類的習慣：從1開始數起)

所以，**一般這樣初始化數組 `var myString = []rune("résumé")`**，而 `len(myString)` 會返回 Byte 長度，也就是 `8`，而非 `6`。

所以，如果我們希望按照 Unicode 碼點索引，而不是按照 Byte 索引，一般可以使用 `[]rune`

這個時候，index會變爲正常，len長度也變爲一致。(實際上 `rune` 是 `int32` 的別名。思考一下它爲什麽 `int32` 就正常了。問題淺顯易見：*因為它能容納 Unicode 碼點，不再受到 UTF-8 編碼中字符長度不固定的影響。*)



---



### Interface(接口) 與 Struct(結構體)

#### Struct(結構體)

結構體(Struct)可以以字段的形式容納多種混合類型

```go
package main

import "fmt"

type gasEngine struct{
    mpg        uint8 // u int8 是一個僅接受整數的int8類型
    gallons    uint8
    ownerInfo  owner // 直接引用了其他的結構體進來
}

type owner struct{
    name string
}

func mian(){
    var myEngine gasEngine = gasEngine{mpg:25, gallons:15}
    // var myEngine gasEngine = gasEngine{25, 15} // 這樣賦值可以被允許
    // myEngine.mpg = 20
    fmt.Println(myEngine.mpg, myEngine.gallons)
    
    // 引入其他結構體后，這樣賦值：
    var myEngine gasEngine = gasEngine{25, 15, owner{"Dontalk"}}
    fmt.Println(myEngine.mpg, myEngine.gallons, myEngine.ownerInfo.name)
}
```



當然，你也可以像這樣書寫：

```go
package main

import "fmt"

type gasEngine struct{
    mpg        uint8
    gallons    uint8
    owner             // 直接引用其他結構體的名字
    int               // 直接引入一個類型
}

type owner struct{
    name string
}

func mian(){
    var myEngine gasEngine = gasEngine{25, 15, owner{"Dontalk"}, 10}
    // 之前的打印方法
    // fmt.Println(myEngine.mpg, myEngine.gallons, myEngine.ownerInfo.name)
    // 現在的打印方法
    fmt.Println(myEngine.mpg, myEngine.gallons, myEngine.name)
}
```



你甚至可以即用即聲名：區別在於它無法複用

```go
package main

import "fmt"

type gasEngine struct{
    mpg        uint8
    gallons    uint8
}

func mian(){
    var myEngine gasEngine = gasEngine{25, 15}
    var myEngine2 = struct{
        mpg        uint8
        gallons    uint8
    }{25,15}
    fmt.Println(myEngine.mpg, myEngine.gallons)
}
```



下面我們做一個方法，用來計算剩下的燃油可以行駛的里程：

```go
package main

import "fmt"

type gasEngine struct{
    mpg        uint8
    gallons    uint8
}

// 假如我的車是電動引擎，我們加入一個數據結構聲明(struct)
type electricEngine struct{
    mpkwh    uint8
    kwh      uint8
}

// 計算燃油車
func (e gasEngine) milesLeft() uint8 {
    return e.gallons*e.mpg
}

// 計算電動車
func (e electricEngine) milesLeft() uint8 {
    return e.kwh*e.mpkwh
}

func canMakeIt(e gasEngine, miles uint8){
	// 此處使用了上面的milesLeft()方法
	if miles <= e.milesLeft(){
		fmt.Println("可以到達目的地")
	}else{
		fmt.Println("無法到達目的地")
	}
}

func mian(){
    var myEngine gasEngine = gasEngine{25, 15}
    canMakeIt(myEngine, 30)
}
```

但是上面的程式有個問題，就是**它只能計算燃油汽車**。

如果我們想「一招通吃」，也就是既支援燃油車，也支援電動車。我們如何做？

#### Interface 接口

這次，我們需要拉出 Interface 了。

```go
package main

import "fmt"

type gasEngine struct{
    mpg        uint8
    gallons    uint8
}

// 假如我的車是電動引擎，我們加入一個數據結構聲明(struct)
type electricEngine struct{
    mpkwh    uint8
    kwh      uint8
}

// 計算燃油車
func (e gasEngine) milesLeft() uint8 {
    return e.gallons*e.mpg
}

// 計算電動車
func (e electricEngine) milesLeft() uint8 {
    return e.kwh*e.mpkwh
}

// 我們可以看到，這個canMakeIt唯一需要用到的就是milesLeft()方法，所以可以將其抽象出來，成為一個interface
//milesLeft() 它不帶參數，并且返回一個uint8。這被稱爲方法簽名
// func canMakeIt(e gasEngine, miles uint8){
// 	// 此處使用了上面的milesLeft()方法
// 	if miles <= e.milesLeft(){
// 		fmt.Println("可以到達目的地")
// 	}else{
// 		fmt.Println("無法到達目的地")
// 	}
// }

type engine interface{
	milesLeft() uint8
}

func canMakeIt(e engine, miles uint8){
	// 此處使用了上面的engine。現在這裏接受傳入任何東西，唯一的要求就是：該對象必須擁有一個milesLeft()方法
	if miles <= e.milesLeft(){
		fmt.Println("可以到達目的地")
	}else{
		fmt.Println("無法到達目的地")
	}
}



func mian(){
    var myEngine gasEngine = gasEngine{25, 15}	// 定義燃油車
	var myElectricEngine electricEngine = electricEngine{10, 100}	// 定義電動車
    canMakeIt(myEngine, 30)				// 計算燃油車的里程
	canMakeIt(myElectricEngine, 30)		// 計算電動車的里程
}
```



---



### 指針

學過C++或者C應該會對其有一定瞭解。首先，指針在Golang内，是一個數據類型，它存儲什麽？存儲的是「内存地址」

譬如：`var p = 0x140000b2020`

```go
package main

func main(){
    var p *int32 // 創建一個指針 -- 一個int32類型數值的内存地址
    var i int32  // 這個就是普通的int32類型
}
```

![Pointer01](./IMAGES/Pointer01.png "Pointer01")

如圖，初始化的**指針是nil** (Golang的nil等同於其他語言的Null/Undefined)，也可以說它還沒有指向任何東西，或者説這個指針還沒有被分配一個用於存儲 int32 數值的地址。

指針它占用是32位還是64位取決於你的計算機系統位數，在64位電腦是8byte



爲了給這個指針分批一個地址，我們可以用内置的 `new` 方法：它的作用是返回一個32位寬的空閑内存地址（創建一個指定類型的零值，並返回其指針。）

```go
package main

func main(){
    var p *int32 = new(int32)
    var i int32
}
```

![Pointer02](./IMAGES/Pointer02.png "Pointer02")

我們又如何取出它/賦值呢？

```go
package main

func main(){
    var p *int32 = new(int32)
    var i int32
    
    fmt.Println("這是一個指針:%v", *p) // 打印指針的值(帶*號)，這也被稱爲 對指針進行解引用
	fmt.Println("\n i 的值是:%v", i) // 打印i的值
}

// 輸出：
// 這是一個指針:0   // 可以看到返回了0，因爲這是 int32 的默認值
// i 的值是:0
```

如果你用一個内存地址來初始化指針的時候，它會將該内存位置清零

也就是説，它會將該内存位置的數值設置爲該類型的 0 值

- `int32` 對應的是 `0`

- `string` 對應的是 `""`

- `bool` 對應的是 `false`

那麽，我們如何賦值呢？

```go
package main

func main(){
    var p *int32 = new(int32)
    var i int32
    
    fmt.Println("這是一個指針:%v", *p) // 打印指針的值(帶*號)，這也被稱爲 對指針進行解引用
	fmt.Println("\n i 的值是:%v", i) // 打印i的值

	*p = 10    // 將 p 所指向的内存位置的數值設置爲 10
}
```

![Pointer03](./IMAGES/Pointer03.png "Pointer03")

注意：`*` 在類型上，也就是賦值時，指的是創建一個指針。而 `*` 在一個變數上的時候，是告訴編譯器我們要引用指針所指向的數值。 

如果你嘗試讀取一個 `nil` 的指針，如 ` var p *int32 = new(int32)` 寫成了 ` var p *int32` ，編譯器就會報錯：你在訪問空指針。這是因爲你還沒有給指針分配(new)内存地址，所以讀取(Println)不出來東西。



**讓我們來製作分身 —— &**

我們可以通過 `&` 來製作一個分身。

*注意：分身不是副本，它本質上是同一個人，只是讓你看起來像是兩個人。所有對分身的操作，最後都會打到原體身上。可是，這樣設置是爲了什麽？很簡單，後面有解釋*

```go
package main

func main(){
    var p *int32 = new(int32)
    var i int32
    
    fmt.Println("這是一個指針:%v", *p) 
	fmt.Println("\n i 的值是:%v", i)

	p = &i
	// 現在 p 引用了 i 的内存地址
	// 也就是説，現在 p 和 i 都引用了内存中同一個 int32 數值
	
    *p = 1 // 我們修改一下p内存的數值為1
    fmt.Println("這是一個指針:%v", *p) 
	fmt.Println("\n i 的值是:%v", i)
}

// 輸出
// 這是一個指針:0
// i 的值是:0
//////// 可以看到，下面我們修改了 *p = 1，連 i 也跟著變化了
// 這是一個指針:1
// i 的值是:1
```

![Pointer04](./IMAGES/Pointer04 "Pointer04")

這就是指針。如果是普通變量呢？有什麽不同？

```go
package main

func main(){
    var p *int32 = new(int32)
    var i int32
    
    fmt.Println("這是一個指針:%v", *p) 
	fmt.Println("\n i 的值是:%v", i)

	p = &i
	
    fmt.Println("這是一個指針:%v", *p) 
	fmt.Println("\n i 的值是:%v", i)

	var k int32 = 2
	i = k
```

**這裡的 i 和 k 是兩個不同的變量，它們不是分身，意味著他們有不同的内存地址位置**

![Pointer05](./IMAGES/Pointer05.png "Pointer05")


**重頭戲來了。它的應用到底是什麽呢？**

看這段切片代碼。***(數組是Array，切片是Slice，實際上Golang用Slice多。Array一般固定長度，Slice動態可變，通過append來擴容)***

```go
package main

import "fmt"

func main(){
    var slice = []int32{1, 2, 3}
	var sliceCopy = slice
	sliceCopy[2] = 4
	fmt.Println(slice)
	fmt.Println(sliceCopy)
}

// 輸出：
// [1 2 4]
// [1 2 4]
```

居然，對sliceCopy的操作，怎麽會影響到母體slice？？

這是因爲在底層内，切片包含了指向底層數組的指針

這是什麽意思？意思是，它們實際上是同一個變數，你的 等於號 只是創建了一個分身，而非副本。所以你對分身做的操作，理應影響到原體。

**yes，我們只是在複製指針，因此，兩個變數引用的都是同一份數據**（Slice 賦值不是單純複製指針，而是複製 Slice Header。）

所以，應用場景在哪？？

對於函式傳參，直接傳副本不是又慢又占内存？你直接發它一個分身，也就是直接告訴它：你要修改或者查詢這個數據，要找這個指針地址，你找過去就能看到我傳進來啥了。

這不就快多了嗎？再擧個例子，你今天有事，要去一趟朋友家，之後去取快件，再到一趟醫院，最後到一趟電信運營商。跑完下來，你時間過去了，人也累着了，需要吃頓好的犒勞自己了(内存)。但是如果一開始，它們自己上門找你，免去了你途中奔波的時間，你輕鬆了，不累，今晚也沒必要額外吃大餐犒勞自己了，直接吃杯面吧，今天又省50$(内存)



使用方法：

```go
package main

import "fmt"

func main() {
	var thing1 = [5]float64{1, 2, 3, 4, 5}
	fmt.Println("thing1的内存地址是: %p", &thing1)
	// var result [5]float64 = square(thing1)
	var result [5]float64 = square(&thing1)
	fmt.Println("result的值是: %v", result)
	fmt.Println("thing1的值是: %v", thing1)
}

// func square(thing2 [5]float64) [5]float64 {
// 這個函數接受一個指針，指向一個[5]float64的數組
func square(thing2 *[5]float64) [5]float64 {
	fmt.Println("thing2的内存地址是: %p", thing2)
	for i := range thing2 {
		thing2[i] = thing2[i] * thing2[i]
	}
	// return thing2
	return *thing2
}

// 輸出
// thing1的内存地址是: 0x1400001e240
// thing2的内存地址是: 0x1400001e240
// result的值是: [1 4 9 16 25]
// thing1的值是: [1 4 9 16 25]
```



---



### Goroutine 多綫程并發

并發并不等同於并行。CPU只有1核心的話，CPU核心會在任務1/2來回彈跳來完成任務。類似js的callback。還有一種就是，你有兩個CPU核心，任務1/2會在不同的核心完成，以達到最快速度。

前者後者都是并發，但是只有後者才是并行。



而Goroutine就是爲了并行執行任務的

```go
package main

import (
	"fmt"
	"math/rand"
	"time"
)

var dbData = []string{"id1", "id2", "id3", "id4", "id5"}

func main() {
	t0 := time.Now()
	for i := 0; i < len(dbData); i++ {
		go dbCall(i)			// 通過go關鍵字，啟用 goroutine 來執行 dbCall 函數
	}
	fmt.Println("總耗時: ", time.Since(t0))
}

func dbCall(i int) {
	// 模擬 DB 查詢，每次查詢時間隨機，範圍在 0 到 2000 毫秒之間
	var delay float32 = rand.Float32() * 2000
	time.Sleep(time.Duration(delay) * time.Millisecond)
	fmt.Println("DB 查詢完成，結果是: ", dbData[i])
}

// 輸出
// 總耗時:  43.416微秒
```

爲什麽沒有返回任何内容？這很像js的callback，你把處理交給背景，但是你沒有回頭接收這個處理結果，甚至都沒有等處理結果，程式就直接跑完了。快當然快，因爲你根本就沒等goroutine返回任何東西。

所以，要配合 `sync` 包的 `waitGroup` 使用

```go
package main

import (
	"fmt"
	"math/rand"
	"time"
	"sync"
)

// waitGroup 是用來等待所有 goroutine 執行完成，避免主線程提前退出。它來自 sync 包。
// 它本質上就是一個計數器，每當我們啟用一個 goroutine，就將計數器加1
// 在結束時我們調用 Done() 方法來通知 WaitGroup 計數器減1
// 之後在最尾調用 wait 方法，等待計數器歸0
// 當 wait 走完，意味著所有 goroutine 都執行完成，主線程可以繼續往下走

var wg = sync.WaitGroup{}
var dbData = []string{"id1", "id2", "id3", "id4", "id5"}

func main() {
	t0 := time.Now()
	for i := 0; i < len(dbData); i++ {
		wg.Add(1) // 第1步：通知 WaitGroup 計數器加1
		go dbCall(i)
	}
	wg.Wait() // 第3步：等待所有 goroutine 執行完成
	fmt.Println("總耗時: ", time.Since(t0))
}

func dbCall(i int) {
	var delay float32 = rand.Float32() * 2000
	time.Sleep(time.Duration(delay) * time.Millisecond)
	fmt.Println("DB 查詢完成，結果是: ", dbData[i])
	wg.Done() // 第2步：通知 WaitGroup 計數器減1
}

// 輸出
// DB 查詢完成，結果是:  id2
// DB 查詢完成，結果是:  id1
// DB 查詢完成，結果是:  id3
// DB 查詢完成，結果是:  id4
// DB 查詢完成，結果是:  id5
// 總耗時:  1.22341416秒
```

如果我們想查詢可以返回到主程序，而不是打印出來。我們來創建一個切片用來存儲：

```go
package main

import (
	"fmt"
	"time"
	"sync"
)

var wg = sync.WaitGroup{}
var dbData = []string{"id1", "id2", "id3", "id4", "id5"}
var results = []string{}

func main() {
	t0 := time.Now()
	for i := 0; i < len(dbData); i++ {
		wg.Add(1)
		go dbCall(i)
	}
	wg.Wait()
	fmt.Println("總耗時: ", time.Since(t0))
	fmt.Println("結果是: ", results)
}

func dbCall(i int) {
	var delay float32 = 2000	// 固定 2000 毫秒(2秒)
	time.Sleep(time.Duration(delay) * time.Millisecond)
	fmt.Println("DB 查詢完成，結果是: ", dbData[i])
	results = append(results, dbData[i])
	wg.Done()
}

// 輸出
// DB 查詢完成，結果是:  id5
// DB 查詢完成，結果是:  id1
// DB 查詢完成，結果是:  id4
// DB 查詢完成，結果是:  id3
// DB 查詢完成，結果是:  id2

// 總耗時:  2.00014046秒
// 結果是:  [id5 id1 id4]
```

上面模擬的就是多個goroutine同時訪問切片，這個時候出現了丟數據的問題了。

這是因爲有進程讀寫的時候，另外一個進程又來凑熱鬧了，導致丟數據了

我們引入一個新的東西 —— 互斥鎖



---



### 互斥鎖 Mutex

加上互斥鎖之後，上面的問題完美解決。

```go
package main

import (
	"fmt"
	"time"
	"sync"
)

var m = sync.Mutex{}			// 互斥鎖，用來保證多個 goroutine 不會同時訪問 results 變數
var wg = sync.WaitGroup{}
var dbData = []string{"id1", "id2", "id3", "id4", "id5"}
var results = []string{}

func main() {
	t0 := time.Now()
	for i := 0; i < len(dbData); i++ {
		wg.Add(1)
		go dbCall(i)
	}
	wg.Wait()
	fmt.Println("總耗時: ", time.Since(t0))
	fmt.Println("結果是: ", results)
}

func dbCall(i int) {
	var delay float32 = 2000
	time.Sleep(time.Duration(delay) * time.Millisecond)
	fmt.Println("DB 查詢完成，結果是: ", dbData[i])
	// goroutine 到這裡，會檢查變數是否加鎖，如果沒有鎖，就給變數加鎖，如果有鎖，就等待鎖解開
	m.Lock()	// 鎖住 results 變數，避免多個 goroutine 同時訪問
	results = append(results, dbData[i])
	// goroutine 處理完上面的事情，會在下面解鎖這個變數，使得其他 goroutine 可以訪問這個變數
	m.Unlock()	// 解鎖 results 變數，允許其他 goroutine 訪問
	wg.Done()
}

// 輸出
// DB 查詢完成，結果是:  id3
// DB 查詢完成，結果是:  id4
// DB 查詢完成，結果是:  id1
// DB 查詢完成，結果是:  id2
// DB 查詢完成，結果是:  id5

// 總耗時:  2.00172526秒
// 結果是:  [id3 id4 id1 id2 id5]
```

但是設置加鎖和解鎖的位置很關鍵，就像js，在不合適的時候查詢變數，會得到 `undefined`

如果我們 Lock 放在 Sleep 上面的話，并發會被破壞，因爲下面 Sleep 程式都被鎖起來了

**直接的Lock和Unlock有個壞毛病，它會阻止其他Gouroutine訪問結果切片，也就是：我關門了，一次只能進來一個，下一個等前面的出去先進來**

所以，有另外一種方法/設計，叫讀寫互斥鎖，用來解決：先開開門，我有急事，我只是問醫生一句話，問完就走，你們繼續。 —— 那就是 `RLock()` 和 `RUnlock()`。他們的 `R` 是 `Read` 的意思。

**如果存在全鎖Lock，它會等待解鎖后再繼續。如果用的是RLock，它將會獲得一個讀鎖，之後繼續執行其餘程式碼。**

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

// var m = sync.Mutex{}
var m = sync.RWMutex{} // 引入讀寫鎖支援
var wg = sync.WaitGroup{}
var dbData = []string{"id1", "id2", "id3", "id4", "id5"}
var results = []string{}

func main() {
	t0 := time.Now()
	for i := 0; i < len(dbData); i++ {
		wg.Add(1)
		go dbCall(i)
	}
	wg.Wait()
	fmt.Println("總耗時: ", time.Since(t0))
	fmt.Println("結果是: ", results)
}

func dbCall(i int) {
	var delay float32 = 2000
	time.Sleep(time.Duration(delay) * time.Millisecond)
	fmt.Println("DB 查詢完成，結果是: ", dbData[i])
	save(dbData[i])
	log()
	wg.Done()
}

func save(result string) {
	m.Lock()
	results = append(results, result)
	m.Unlock()
}

func log() {
	m.RLock()
	fmt.Println("目前results的值是: ", results)
	m.RUnlock()
}

// 輸出
// 目前results的值是: [id4 id2]
// 目前results的值是: [id4 id2]
// 目前results的值是: [id4 id2 id1]
// 目前results的值是: [id4 id2 id1 id5]
// 目前results的值是: [id4 id2 id1 id5 id3]
// 總耗時:  2.002034123秒
// 結果是:  [id4 id2 id1 id5 id3]
```

互斥鎖本質上就是避免資源被同時「插入」，導致被「插♂坏」



---



### Channel(與Goroutine的協同)

你可以將 Channel 看作是讓 Goroutine 互相傳遞信息的一種方法

Channel 的主要特點

1. 能持有數據。比如一個整數，一個切片或者其他任何類型

2. 它的發送和接收操作可以安全地在多個 Goroutine 之間並發使用，也就是說我們在讀寫内存時可以避免數據競爭

3. 可以監聽數據何時被添加到 Channel 或從中移除，并且我們可以阻塞代碼執行，直到其中一個事件發生

你也可以簡單地理解為：

Channel 是用來協調 Goroutine 的通信管道。它允許不同的 Goroutine 在合適的時機交換數據、分配任務、傳遞執行結果，或者等待彼此完成某項操作。它不只是傳遞數據，也是一種同步機制。

簡單來說：Goroutine 負責並發執行任務，而 Channel 負責讓它們有序地交換信息。



讓我們簡單寫一段：

```go
package main

import (
	"fmt"
)

func main() {
	var c = make(chan int)
	c <- 1
	var i = <-c
	fmt.Println(i)
}

// 輸出
// Deadlock!
```

啊哈！抛出死鎖！！！

我們需要配合 goroutines 來正確使用

```go
package main

import (
	"fmt"
)

func main() {
	var c = make(chan int)
	go process(c)	// 這裡啟用一個goroutine。程序走到下面打印處，等待Channel被設置一個值
	fmt.Println(<-c)		// main注意到值已經被設置，之後打印出來
	// (我們這裡直接打印process彈出的值，而不是先將值放入變數再打印)
}

func process(c chan int) {
	c <- 123		// 我們在這裡設置一個值到Channel中，並退出此函式
}
```

下面演示多次調用：

```go
package main

import (
	"fmt"
)

func main() {
	var c = make(chan int)
	go process(c)
	for i := range c {
		fmt.Println(i)
	}
}

func process(c chan int) {
	for i := 0; i < 5; i++ {
		c <- i
	}
}

// 輸出
// 0
// 1
// 2
// 3
// 4
// fatal error: all goroutines are asleep - deadlock!
```

偶不，死鎖錯誤又抛出了。這是爲什麽？

這是因爲打印完0-4的所有值之後，main會回到循環頂部等待下一個值

但是最後一條信息，被process放鴿子了，它沒有繼續發送任何消息了，所以就死鎖了。

所以，**我們必須在退出進程之前，關掉 Channel**

```go
package main

import (
	"fmt"
)

func main() {
	var c = make(chan int)
	go process(c)
	for i := range c {
		fmt.Println(i)
	}
}

func process(c chan int) {
	defer close(c)	// 在函式結束時關閉Channel，避免死鎖
	for i := 0; i < 5; i++ {
		c <- i
	}
	// 或者用這個，效果同理。但是用defer比較好，避免遺漏
	// close(c)	// 關閉Channel，避免死鎖
	// 			// 這會通知使用此 Channel 的其他任何進程：俺滴任務..完成辣！
	// 			// 隨後，main就會跳出循環並退出
}

// 輸出
// 0
// 1
// 2
// 3
// 4
```

接下來，讓我們瞭解一下 **Channel 的 緩衝通道**

我們現在可以同時在 Channel 中存儲多個值

我們可以像這樣創建一個能存儲5個整數的緩衝通道

**當我們使用 普通 通道運行程序時，Process 函式會一直保持活躍狀態，直到 main 處理完 Channel**：

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	var c = make(chan int)
	go process(c)
	for i := range c {
		fmt.Println(i)
		time.Sleep(time.Second * 1)	// 假設我們想在打印前做一些工作，這需要耗時 1s
	}
}

func process(c chan int) {
	defer close(c)
	for i := 0; i < 5; i++ {
		c <- i
	}
	fmt.Println("process 結束")
}

// 輸出
// 0
// (等待1秒)
// 1
// (等待1秒)
// 2
// (等待1秒)
// 3
// (等待1秒)
// 4
// process 結束
```

但，**實際上沒必要讓 Process 函式一直等著，它可以快速完成工作之後退出，讓main去忙自己的事情**。通過使用容量爲 5 的緩衝區，Process 函式可以在 Channel 中添加最多 5 個值，而無需等待 main 爲其騰出空間。

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	var c = make(chan int, 5)	// 設置Channel的緩衝區大小為5，就那麽簡單
	go process(c)
	for i := range c {
		fmt.Println(i)
		time.Sleep(time.Second * 1)
	}
}

func process(c chan int) {
	defer close(c)
	for i := 0; i < 5; i++ {
		c <- i
	}
	fmt.Println("process 結束")
}

// 輸出
// process 結束（直接完成了，下面的main還在運行並讀取Channel中的值）
// 0
// (等待1秒)
// 1
// (等待1秒)
// 2
// (等待1秒)
// 3
// (等待1秒)
// 4
```



---



## 結語

@Alex Mux 的 Learn GO Fast: Full Tutorial ([https://www.youtube.com/watch?v=8uiZC0l4Ajw)](https://www.youtube.com/watch?v=8uiZC0l4Ajw) 教學真的是一個非常棒的教學，但是要求閲覽者有其他編程語言積纍和Golang的一些基礎。 

我非常推薦大家閲覽原影片。

而上文僅僅是依照其製作的影片，加入一些理解后，書寫的筆記(針對重點)，方便我，也方便大家。



告辭。
