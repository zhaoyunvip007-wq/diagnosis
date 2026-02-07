# GitHub Pages 部署指南

## 📌 目标

把问卷网页部署到网上，生成链接，可以在微信里直接打开填写。

---

## 🎯 你将得到

部署完成后，你会得到4个可以分享的网址：

1. 免费版问卷：`https://你的用户名.github.io/diagnosis/免费版-15分钟快速诊断.html`
2. 收费版问卷：`https://你的用户名.github.io/diagnosis/收费版-深度诊断.html`
3. 免费版成功页：`https://你的用户名.github.io/diagnosis/success.html`
4. 收费版成功页：`https://你的用户名.github.io/diagnosis/success-premium.html`

---

## ⚠️ 部署前必须做的一件事

因为我在代码里写了一个临时的URL，你需要先修改两个文件：

### 修改免费版问卷

打开文件：`免费版-15分钟快速诊断.html`

找到这一行（大约在第252行）：
```html
<input type="hidden" name="_next" value="https://zhaozhangyun.github.io/success.html">
```

**暂时改成：**
```html
<input type="hidden" name="_next" value="https://formsubmit.co/thankyou">
```

### 修改收费版问卷

打开文件：`收费版-深度诊断.html`

找到这一行（大约在第93行）：
```html
<input type="hidden" name="_next" value="https://zhaozhangyun.github.io/success-premium.html">
```

**暂时改成：**
```html
<input type="hidden" name="_next" value="https://formsubmit.co/thankyou">
```

**说明：** 这样用户提交后会跳转到FormSubmit的默认感谢页面。等你部署完成后，再把这两个URL改成你自己的。

---

## 📝 部署步骤（详细版）

### 第1步：注册GitHub账号

1. 打开 https://github.com
2. 点击右上角 "Sign up"
3. 填写邮箱、密码、用户名
4. 完成验证

**记住你的用户名，后面会用到。**

---

### 第2步：创建仓库

1. 登录后，点击右上角 "+" → "New repository"

2. 填写仓库信息：
   - Repository name: `diagnosis` （或任何你喜欢的名字）
   - Description: "AI副业诊断问卷"
   - 选择 "Public"（公开）
   - ✅ 勾选 "Add a README file"

3. 点击 "Create repository"

---

### 第3步：上传文件

1. 在仓库页面，点击 "Add file" → "Upload files"

2. 把这4个文件拖进去：
   - ✅ 免费版-15分钟快速诊断.html
   - ✅ 收费版-深度诊断.html
   - ✅ success.html
   - ✅ success-premium.html

3. 在底部填写提交信息：
   - Commit message: "上传诊断问卷"

4. 点击 "Commit changes"

---

### 第4步：开启GitHub Pages

1. 在仓库页面，点击 "Settings"（设置）

2. 在左侧菜单找到 "Pages"

3. 在 "Source" 下：
   - Branch: 选择 "main"
   - Folder: 选择 "/ (root)"

4. 点击 "Save"

5. 等待1-2分钟，刷新页面

6. 看到绿色提示：
   ```
   Your site is published at https://你的用户名.github.io/diagnosis/
   ```

**复制这个网址！**

---

### 第5步：测试网址

在浏览器打开：
```
https://你的用户名.github.io/diagnosis/免费版-15分钟快速诊断.html
```

**如果能正常打开，说明部署成功了！**

---

### 第6步：修改成功页面URL（重要）

现在你需要把问卷里的成功页面URL改成你自己的。

#### 修改免费版问卷

1. 在GitHub仓库页面，点击 `免费版-15分钟快速诊断.html`
2. 点击右上角的铅笔图标（编辑）
3. 找到这一行：
   ```html
   <input type="hidden" name="_next" value="https://formsubmit.co/thankyou">
   ```
4. 改成：
   ```html
   <input type="hidden" name="_next" value="https://你的用户名.github.io/diagnosis/success.html">
   ```
   **记得把"你的用户名"改成你的真实GitHub用户名！**

5. 点击底部 "Commit changes"

#### 修改收费版问卷

1. 同样的步骤，打开 `收费版-深度诊断.html`
2. 找到：
   ```html
   <input type="hidden" name="_next" value="https://formsubmit.co/thankyou">
   ```
3. 改成：
   ```html
   <input type="hidden" name="_next" value="https://你的用户名.github.io/diagnosis/success-premium.html">
   ```
4. 提交修改

---

### 第7步：激活FormSubmit（只需做一次）

1. 用手机或电脑打开你的问卷链接
2. 随便填一些内容，提交
3. 你会收到一封来自FormSubmit的邮件（402784090@qq.com）
4. **必须点击邮件里的激活链接**
5. 激活后，以后所有提交都会自动发到你邮箱

---

## ✅ 完成！

现在你可以：

1. **把链接发给客户**
   ```
   免费版：https://你的用户名.github.io/diagnosis/免费版-15分钟快速诊断.html
   收费版：https://你的用户名.github.io/diagnosis/收费版-深度诊断.html
   ```

2. **生成二维码**
   - 打开 https://cli.im （草料二维码）
   - 粘贴你的问卷链接
   - 生成二维码，下载图片
   - 发给客户扫码填写

3. **缩短链接**（可选）
   - 打开 https://dwz.cn （短链接生成）
   - 粘贴你的问卷链接
   - 生成短链接，更容易分享

---

## 📱 在微信里使用

**直接发链接：**
- 把链接发给客户
- 客户点击后会在微信内置浏览器中打开
- 填写完提交即可

**用二维码：**
- 把二维码图片发给客户
- 客户长按识别二维码
- 自动打开问卷

**发朋友圈：**
- 截图二维码
- 配上文案发朋友圈
- 感兴趣的人扫码填写

---

## 🔧 后续修改

如果你想修改问卷内容：

1. 在GitHub仓库页面，点击要修改的文件
2. 点击右上角铅笔图标
3. 修改内容
4. 点击 "Commit changes"
5. 等1-2分钟，网页自动更新

**不需要重新部署，改完就生效。**

---

## ❓ 常见问题

### Q1：网页打不开？
A：等1-2分钟，GitHub Pages需要一点时间生效。

### Q2：中文文件名乱码？
A：浏览器会自动转码，不影响使用。或者把文件名改成英文：
- `free.html`（免费版）
- `premium.html`（收费版）

### Q3：提交后收不到邮件？
A：
1. 检查垃圾邮件箱
2. 确认已经点击FormSubmit的激活链接
3. 重新测试提交

### Q4：想换邮箱？
A：
1. 修改HTML文件里的邮箱地址
2. 重新激活FormSubmit

### Q5：网页被微信拦截？
A：
1. 用短链接代替长链接
2. 或者用二维码方式分享
3. 避免在链接里出现敏感词

---

## 🎉 你做到了！

现在你有了：
- ✅ 专业的诊断问卷网页
- ✅ 可以在微信里直接使用
- ✅ 自动收集数据到邮箱
- ✅ 美观的成功提示页面

**开始分享给你的潜在客户吧！**

---

创建时间：2026年2月7日
版本：V1.0
