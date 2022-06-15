# gcc介紹
這邊將介紹如何使用gcc將C語言程式碼編譯成可執行程式，以下將會介紹編譯的過程，程式控制的基本選項和參數，gcc警告選項，編譯器優化等...
gcc(GNU Compiler Collection)為跨平台編譯程式，作用為把.c檔編譯成一個執行檔，總共會執行以下四個步驟:

1. 預處理(preprocessing)，產生 .i 的檔案
2. 編譯(compiling)將預處理的檔案組譯成組合語言, 產生 .s 的檔案
3. 組譯(assembling)將組合語言變成機器碼 .o 的檔案
4. 連接(linking)連接函式庫與其他檔案，產生可執行檔

而gcc發展至今，不僅支援C語言，有支援C++, Java, Objective-C等等，因此，gcc由原本GNU C Compiler，逐漸轉變為GNU Compiler Collection。
嚴格說起來，gcc並不是編譯器，由他的全名GUN Compiler Collection可知道他是種編譯器套裝，概念上更像是種Compiler driver，gcc可以啟動連接器(linker)，組譯器(assembler)等元件。

# 目前支援的語言
* 以2011年10月26日釋出的4.6.2版為準，本編譯器版本可處理下列語言：
* Ada（GNAT） 
* C（GCC，帶 GNU 拓展） 
* C++（G++，帶 GNU 拓展） 
* Fortran（Fortran 77: G77，Fortran 90: GFORTRAN） 
* Java（編譯器：GCJ；直譯器：GIJ（英語：GNU Interpreter for Java）） 
* Objective-C（GOBJC） Objective-C++ Go

參考資料:https://zh.m.wikipedia.org/zh-tw/GCC

https://ithelp.ithome.com.tw/articles/10257387