Comparison of the N64 modes in [bass](https://github.com/ARM9/bass) and [armips](https://github.com/Kingcom/armips).

## Project ##

| bass    | armips  | |
| ------- | ------- | --- |
| **Yes** | **Yes** | Open source |
| **Yes** | **Yes** | Cross-platform |
| No      | **Yes** | N64 support merged to upstream |
| ?       | **Yes** | In active development |

## MIPS support ##
| bass    | armips  | |
| ------- | ------- | --- |
| **Yes** | **Yes** | MIPS III support |
| No      | **Yes** | Built-in GP register name support |
| No      | **Yes** | Built-in FP register name support |
| No      | **Yes** | Built-in COP0 register name support |
| No      | **Yes** | Parser aware of opcode argument types (registers, immediates etc.)|
| No      | **Yes** | `li`/`la` pseudo-ops automatically adapts to size of constant |
| No      | **Yes** | Unaligned load/store pseudo-op support |
| No      | **Yes** | Full-address load/store pseudo-op support |

## RSP support ##

| bass    | armips  | |
| ------- | ------- | --- |
| **Yes** | **Yes** | RSP support |
| No      | **Yes** | Vector register name support |
| No      | **Yes** | Standard vector element syntax |
## Directives and features ##
| bass    | armips  | |
| ------- | ------- | --- |
| **Yes** | **Yes** | Overwriting files |
| **Yes** | **Yes** | Editing multiple files |
| **Yes** | **Yes** | Source includes |
| **Yes** | **Yes** | Inserting binary files |
| **Yes** | **Yes** | Defines |
| **Yes** | **Yes** | User-defined macros |
| **Yes** | **Yes** | Math expressions |
| **Yes** | **Yes** | Float constants |
| No      | **Yes** | Float evaluations in math expressions | 
| **Yes** | **Yes** | If/else directives | 
| **Yes** | **Yes** | Ifdef directive | 
| **Yes** | **Yes** | Fill directive | 
| No<sup>[1](#note1)</sup> | **Yes** | Align directive | 
| No<sup>[2](#note2)</sup> | **Yes** | Area directive | 
| **Yes**<sup>[3](#note3)</sup> | **Yes**<sup>[3](#note3)</sup> | Modifiable PC<->file offset mapping | 
| **Yes** | **Yes** | File offset-based origin directive | 
| No<sup>[1](#note1)</sup> | **Yes** | PC-based origin directive | 
| **Yes** | **Yes** | Custom warning/error/notice messages |
| No | **Yes** | Standard escape character syntax, plain `;` and `'` in strings |
| **Yes** | **Yes** | Custom string encodings |
| No      | **Yes** | Built-in Shift-JIS support |
| No      | **Yes** | Support for importing ELF object files |

<a name="note1">1</a> - usually done by custom macros<br />
<a name="note2">2</a> - if and custom error messages can be used instead<br />
<a name="note3">3</a> - statements in bass and armips work somewhat different from each other<br />