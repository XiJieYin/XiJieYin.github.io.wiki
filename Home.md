# 如何使程序正常运行

 ```flow
st=>start: 开始框
op=>operation: 处理框
cond=>condition: 判断框(是或否?)
sub1=>subroutine: 子流程
io=>inputoutput: 输入输出框
e=>end: 结束框
st->op->condcond(yes)->io->econd(no)->sub1(right)->op
```