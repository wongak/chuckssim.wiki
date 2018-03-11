```
cond:
 signal.Z 24 >
 energy 50 <
body:
  signal.A 1 add
  shoot 1 set
  // emit sends out all signals
  emit 1 set

cond:
  ...
```