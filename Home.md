1、重置机器码：
国内重置机器码脚本（在线更新）：
【MacOS】
curl -fsSL https://aizaozao.com/accelerate.php/https://raw.githubusercontent.com/yuaotian/go-cursor-help/refs/heads/master/scripts/run/cursor_mac_id_modifier.sh | tee /tmp/cursor_mac_id_modifier.sh && sudo chown root:wheel /tmp/cursor_mac_id_modifier.sh && sudo chmod +x /tmp/cursor_mac_id_modifier.sh && sudo bash /tmp/cursor_mac_id_modifier.sh && rm /tmp/cursor_mac_id_modifier.sh

【Linux】
curl -fsSL https://aizaozao.com/accelerate.php/https://raw.githubusercontent.com/yuaotian/go-cursor-help/refs/heads/master/scripts/run/cursor_linux_id_modifier.sh | sudo bash

【Win】
irm https://aizaozao.com/accelerate.php/https://raw.githubusercontent.com/yuaotian/go-cursor-help/refs/heads/master/scripts/run/cursor_win_id_modifier.ps1 | iex

2、清除vscode数据库
![image](https://github.com/user-attachments/assets/9220cb72-356a-4609-b395-af61280b7f7c)

DELETE FROM ItemTable WHERE key LIKE '%augment%'

C:\Users\admin\AppData\Roaming\Code\User\globalStorage

3、更换账号


新方法：
git clone https://github.com/secondly/augment-vip.git
cd augment-vip
python install.py

.venv/bin/augment-vip clean  # macOS/Linux
.venv\Scripts\augment-vip clean  # Windows

