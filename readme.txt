Typora 1.9.5 本地修改指南 (仅供学习测试)

⚠️ 修改前必读：
1. 操作前请务必关闭 Typora 软件。
2. 建议在修改任何文件前，先原文件复制一份备份（比如加个 .bak 后缀），以防出错。
3. 如果修改后软件打不开，将备份文件恢复即可。

==================================================
1. 激活修改方式
==================================================
路径：Typora\resources\page-dist\static\js\
文件：找到包含 LicenseIndex 字样的 .js 文件（例如：LicenseIndex.180dd4c7.4da8909c.chunk.js）

修改内容：
找到代码：hasActivated="true"==e.hasActivated
修改为：hasActivated="true"=="true"


==================================================
2. 去掉未激活按钮和已激活弹窗的修改方式
==================================================

【2.1 消除启动时的“已激活”弹窗】
路径：Typora\resources\page-dist\
文件：license.html

修改内容：
用文本编辑器（如记事本）打开，拉到最后面，找到：
</body></html>

将其替换为：
</body><script>window.onload=function(){setTimeout(()=>{window.close();},5);}</script></html>


【2.2 彻底隐藏左下角的“未激活 ×”按钮】
路径：Typora\resources\appsrc\window\
文件：frame.js

修改内容：
用文本编辑器打开，滚动到文件最末尾，另起一行，粘贴以下代码：
setTimeout(function () {
    for (var i = 0; i < document.body.children.length; i++) {
        if (document.body.children[i].textContent == '未激活 ×') {
            document.body.children[i].style.display = 'none';
            break;
        }
    }
}, 600);

==================================================
大功告成！
保存所有修改过的文件，重新打开 Typora 即可完美使用。