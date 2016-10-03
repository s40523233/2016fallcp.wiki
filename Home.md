Welcome to the 2016fallcp wiki!
Welcome to the 2016fallcp_hw wiki!

本課程倉儲包含兩班計算機程式課程的分組作業子倉儲, 採用 submodule 進行設定與更新

a, b 兩班分組分別設定於 users/a 與 users/b 目錄中, 例如, a 班第 100 組的分組目錄設為 users/a/g100

指令:

假設 a 班 g100 對應的分組倉儲位於: https://github.com/scrum-1/2016fallcp_ag100

則首先確定已經在 2016fallcp_hw 的近端倉儲中, 以 git checkout 指令將分支切為 gh-pages 分支, 然後利用

git submodule add -b gh-pages https://github.com/scrum-1/2016fallcp_ag100 users/a/g100

將 https://github.com/scrum-1/2016fallcp_ag100 倉儲中的 gh-pages 分支, 設為 2016fallcp_hw 倉儲 gh-pages 分支中的子模組

此時, 將會以 https://github.com/scrum-1/2016fallcp_ag100 設定當下的最新版本, 當作 users/a/g100 子模組的對應版本

在 users/a/g100 子模組對應版本未變更之前, 使用者 git clone https://github.com/mdecourse/2016fallcp_hw 倉儲, 將會取得設定當下的子模組版本.

隨著子模組 https://github.com/scrum-1/2016fallcp_ag100 中的 gh-pages 分支不斷改版後, 假如 https://github.com/mdecourse/2016fallcp_hw 倉儲希望將 users/a/g100 子模組中的 gh-pages 分支對應版本更新為最新版本 (而非先前設定時的版本), 則必須在近端 git clone 後, 先切換分支到 gh-pages, 利用 git submodule update --init 取得先前設定時的版本內容後, 然後進入 users/a/g100 目錄, 利用 git pull origin gh-pages, 拉下子模組最新版本內容, 然後再提交推送到 2016fallcp_hw 倉儲的 gh-pages 分支中. 之後使用者再 git clone 作業倉儲後同時 git submodule update --init, 就可以取得各組作業子模組的最新版本.