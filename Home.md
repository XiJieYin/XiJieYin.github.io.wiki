# 如何使程序正常运行


```mermaid
graph TD
start[开始] --> conditionA{检查用户是否存在}
conditionA -- 501 --> inputA[未注册小程序]
conditionA -- 502 --> inputB[已注册用户信息, 但是未进行人脸认证]
conditionA -- 503 --> inputC[已完成注册]

inputA -- uni.login 获取 code 与 后台交换 code --> inputD[获取后台存储 code]
inputD --> inputK[客户手动点击弹窗]
inputK --> conditionD((注册/登录))
conditionD -- 状态 501 --> inputE[拿后台交换到的code注册,获取certToken]
inputE -- 拿 certToken 跳转 人脸识别 --> conditionB{跳转网证, 进行人脸}
conditionB -- 人脸成功回调 --> inputF[提交code,certToken,保存用户信息]
conditionB -- 人脸失败回调 --> inputK

inputF -- 登录 --> inputG[获取用户信息, 设置登录时效为7天]
inputG --> stop[结束]

inputB --> inputK
conditionD -- 状态 502, 拿 certToken 跳转 人脸识别 --> conditionB{跳转网证, 进行人脸}

inputC --> inputK
conditionD -- 状态 503 --> conditionC{登录是否超时}
conditionC -- yes --> inputI[登录状态 false,点击页面重新登录]
conditionC -- no --> stop
inputI -- 登录 --> inputG[获取用户信息, 设置登录时效为7天]
```