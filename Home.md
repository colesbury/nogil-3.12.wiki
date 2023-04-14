Diff excluding mimalloc and some generated files:

```
git diff v3.12.0a4 --stat ':(exclude)*/clinic/*.c.h' ':(exclude)Objects/mimalloc' ':(exclude)Include/mimalloc' ':(exclude)*.yml' ':(exclude)Include/opcode.h' ':(exclude)Include/internal/pycore_token.h' ':(exclude)Include/internal/pycore_opcode.h'
```