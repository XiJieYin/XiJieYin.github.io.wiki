# 如何使程序正常运行

```flowchat
st=>start: 接取代码（clone）
e=>end: 提交远程
op1=>operation: coding
op2=>operation: 提交本地
op3=>operation: 拉取远程（可能别人也提交了）
c1=>condition: 是否有冲突
merge=>operation: 合并

st->op1(bottom)->op2(bottom)->op3(bottom)->c1
c1(yes,left)->merge
c1(no,bottom)->e
merge->e
```