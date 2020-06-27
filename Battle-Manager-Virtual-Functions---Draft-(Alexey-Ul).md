```
//A couple of thoughts about the battle manager virtual functions table and its memory offsets (by Alexey-Ul)
//0x00 - destructor
//0x04 - after select arena start, best place for initialize girls void*(void* int int)
//0x08 - After exit on selection screen or menu
//0x0c - Progress??
//0x10 - announcement say start round
//0x14 - After load black scree
//0x18 - Progress???
//0x1c - After round
//0x20 - After battle (KO)
//0x24 - After battle girls talk
//0x28 - ??????????
//0x2c - before last hit in round  void*(void* void* int)
//0x30 - after stat round and before round end pure battle()
//0x34 - at the start before "start round" logo int is 1 and it becomes 2 after logo and becomes 3 after the end of round
//       and becomes 5 after final round before logo and and 6 after final and 7 after girls talks states void*(void* void* int) 
//0x38 - After select arena render or draw()
//0x3c - After select arena render????
//0x40 - After select arena render???? Last function???
```