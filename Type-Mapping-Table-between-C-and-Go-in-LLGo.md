| C type | Go Type | Note |
| ---- | ---- | ---- |
| char | c.Char | |
| short | int16 | |
| int | c.Int | |
| long | int32 | c.Long |
| long long | int64 | |
| unsigned char | uint8 | |
| unsigned short | uint16 | |
| unsigned int | c.Uint | |
| unsigned long | uint32 | c.Ulong |
| unsigned long long | uint64 | |
| size_t | uintptr | |
| sssize_t | int | |
| float | float32 | c.Float |
| double | float64 | c.Double |
| complex float | complex64 |
| complex double | complex128 |
| void* | c.Pointer | |
| T* | *T | |
| T[] (in parameter) | *T |  |
| T[N] (in parameter) | *T | fake array |
| T[N] (in struct) | [N]T | array |
| func ptr (in parameter) | func | LLGo knows `func ptr` in C function parameters is `func ptr` not `closure` |
| func ptr (in struct) | c.Pointer | C `func ptr` not Go `func()` |
| struct | struct | |

