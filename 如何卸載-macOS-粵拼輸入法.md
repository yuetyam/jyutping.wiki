首先去 系統設定 → 鍵盤 → 輸入方式，移除「粵拼/Jyutping」。

跟住刪除以下檔案／檔案夾：
~~~bash
/Library/Input\ Methods/Jyutping.app
~/Library/Application\ Scripts/org.jyutping.inputmethod.Jyutping
~/Library/Containers/org.jyutping.inputmethod.Jyutping
~/Library/Preferences/org.jyutping.inputmethod.Jyutping.plist
~~~

最後，登出電腦再登入，或者重啓電腦。