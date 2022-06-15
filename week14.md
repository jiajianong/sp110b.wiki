## 如何在Linux中做TTY之間切換
Linux 中有 7 個 tty，可以使用 CTRL+ALT+Fn 鍵在不同的 TTY 之間切換。例如，要切換到 tty1，我們按下 CTRL+ALT+F1。這就是 tty1 在 Ubuntu 18.04 LTS 服務器中的樣子。

在某些 Linux 版本中（例如，從 Ubuntu 17.10 開始），登錄屏開始使用 1 號虛擬控制檯。因此，你需要按 CTRL+ALT+F3 到 CTRL+ALT+F6 來訪問虛擬控制檯。要返回桌面環境，請在 Ubuntu 17.10 及更高版本上按下 CTRL+ALT+F2 或 CTRL+ALT+F7。

目前爲止我們看到我們可以使用 CTRL+ALT+Fn（F1 - F7）在 TTY 之間輕鬆切換。但是，如果出於任何原因你不想使用功能鍵，那麼在 Linux 中有一個名爲 chvt 的簡單命令。

參考資料:https://www.twblogs.net/a/5ba004d42b71771a4da850ba