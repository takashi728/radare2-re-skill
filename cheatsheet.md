# r2 Quick Reference

## Open
```
r2 bin         r2 -w bin        r2 -d bin        r2 -A bin
r2 -c "cmd" bin                 r2 -q -c"afl" bin (quiet)
```

## Analysis
```     | aa  aaa  aaaa          | aab aac aar aap aan
afl      list funcs              pdf @func  disassemble
afi      func info               axt @addr  xrefs to
axf      xrefs from              afn name@addr  rename
```

## Navigation
```     | s addr  s sym.main  s-1 s+1  u/U
sr pc    seek to PC              ss   seek stack
so N     seek Nth insn           s--  seek back block
```

## Info
```     | iI  ii  iE  iS  iz  izz  ie  iC  iL
```

## Search
```     | /string  /x 9090  /v value  /w wide
/a "jmp eax"   search asm          /r sym.func  ROP gadgets
e search.to=   e search.from=      constrain range
```

## Write
```     | wa "nop"  wao nop  wx 9090  wc wci
wao?     list wao ops              waf file.asm
e io.cache=true  enable cache      wx @ addr!len
```

## Debug
```     | dc dcu dcs  db dbc db-  dr drr
dbt      backtrace                 dm  mem maps
ds dso dsi  step                  de  detach
```

## Visual
```     | V  p(cycle)  space(graph)  c(cursor)
gg       go to addr                ;   add comment
A        visual asm                x/X xrefs to/from
_        flags HUD                 q   quit visual
VV @func  graph mode               VVV web graph
```

## Grep ~
```     | afl~main  iz~password  pd 20~jmp
afl~main[0]  first match          afl~main:0  invert
iz~{str}     second col           afl~?   count
```

## Iterators @@
```     | afl @@ sym.*  axt @@ sym.*  pd 5 @@ fcn.*
```

## Config
```     | e asm.emu=true  e io.cache=true  e scr.color=1
```
