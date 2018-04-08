|Code	|Instruction	|Aliases	|Requirements		|Encoding	|Name					|Operand		|Editing	|Next
|:---:	|:---		|:---		|:---			|:---		|:---					|:---			|:---		|:---
|`00`	|TC K		|TCR K		|K != 3,4,6		|`00000+K`	|Transfer Control (with Return)		|Not 3,4,6		|-		|**K**
|	|TC A		|XXALQ		|			|`00000`	|					|			|		|
|	|TC L		|XLQ		|			|`00001`	|					|			|		|
|	|TC Q		|RETURN		|			|`00002`	|					|			|		|
|`00`	|RELINT		|		|			|`00003`	|Allow Interrupt			|-			|-		|I+1
|`00`	|INHINT		|		|			|`00004`	|Inhibit Interrupt			|-			|-		|I+1
|`00`	|EXTEND		|		|			|`00006`	|Extracode				|-			|-		|I+1
|`01`	|CCS K		|		|QC = 0			|`10000+K`	|Count, Compare, & Skip			|Erasable		|Y		|**I+1,2,3,4**
|`01`	|TCF K		|		|QC != 0		|`10000+K`	|Transfer Control to Fixed		|Fixed			|-		|K
|	|TCF (I+1)	|NOOP		|			|`10001+I`	|					|			|		|
|`02`	|DAS		|		|QC = 0			|**`20001+K`**	|Double Add to Storage			|Erasable		|Y		|I+1
|	|DAS		|DDOUBL		|			|`20001`	|					|			|		|
|`02`	|LXCH		|		|QC = 1			|`22000+K`	|Exchange L & K				|Erasable		|Y		|I+1
|	|LXCH ZERO	|ZL		|			|`22007`	|					|			|		|
|`02`	|INCR		|		|QC = 2			|`24000+K`	|Increment				|Erasable		|Y		|I+1
|`02`	|ADS		|		|QC = 3			|`26000+K`	|Add to Storage				|Erasable		|Y		|I+1
|`03`	|CA K		|CAF K, CAE, K	|			|`30000+K`	|Clear and Add				|Any			|Y		|I+1
|	|CA A		|NOOP		|			|`30000`	|					|			|		|
|`04`	|CS K		|		|			|`40000+K`	|Clear and Subtract			|Any			|Y		|I+1
|	|CS A		|COM		|			|`40000`	|					|			|		|
|`05`	|INDEX K	|NDX K		|QC = 0, K != 17	|`50000+K`	|Index Next Instruction			|Erasable & Not 17	|Y		|I+1
|`05`	|RESUME		|		|			|`50017`	|Resume Interrupted Program		|-			|-		|I+1
|`05`	|DXCH K		|		|QC = 1			|**`52001+K`**	|Double Exchange			|Erasable		|Y		|I+1
|	|DXCH FB	|DTCF		|			|`52005`	|					|			|		|
|	|DXCH Z		|DTCB		|			|`52006`	|					|			|		|
|`05`	|TS K		|		|QC = 2			|`54000+K`	|Transfer to Storage			|Erasable		|Y		|**I+1,2**
|	|TS A		|OVSK		|			|`54000`	|					|			|		|
|	|TS Z		|TCAA		|			|`54005`	|					|			|		|
|`05`	|XCH K		|		|QC = 3			|`56000+K`	|Exchange A & K				|Erasable		|Y		|I+1
|`06`	|AD K		|		|			|`60000+K`	|Add					|Any			|Y		|I+1
|	|AD A		|DOUBLE		|			|`60000`	|					|			|		|
|`07`	|MASK K		|MSK K		|			|`70000+K`	|Mask A by K				|Any			|**NO**		|I+1
|`10`	|READ KC	|		|PC = 0			|`00000+KC`	|Read Channel KC			|Channel		|-		|I+1
|`10`	|WRITE KC	|		|PC = 1			|`01000+KC`	|Write Channel KC			|Channel		|-		|I+1
|`10`	|RAND KC	|		|PC = 2			|`02000+KC`	|Read and Mask				|Channel		|-		|I+1
|`10`	|WAND KC	|		|PC = 3			|`03000+KC`	|Write and Mask				|Channel		|-		|I+1
|`10`	|ROR KC		|		|PC = 4			|`04000+KC`	|Read or Superimpose			|Channel		|-		|I+1
|`10`	|WOR KC		|		|PC = 5			|`05000+KC`	|Write or Superimpose			|Channel		|-		|I+1
|`10`	|RXOR KC	|		|PC = 6			|`06000+KC`	|Read and Invert			|Channel		|-		|I+1
|~~`10`~~|~~EDRUPT~~	|		|~~PC = 7~~		|~~`07000+KC`~~	|~~(For machine checkout only)~~	|			|		|
|`11`	|DV K		|		|QC = 0			|`10000+K`	|Divide					|Erasable		|**NO**		|I+1
|`11`	|BZF K		|		|QC != 0		|`10000+K`	|Branch Zero to Fixed			|Fixed			|-		|**K, I+1**
|`12`	|MSU K		|		|QC = 0			|`20000+K`	|Modular Subtract			|Erasable		|Y		|I+1
|`12`	|QXCH K		|		|QC = 1			|`22000+K`	|Exchange Q & K				|Erasable		|Y		|I+1
|	|QXCH ZERO	|ZQ		|			|`22007`	|					|			|		|
|`12`	|AUG K		|		|QC = 2			|`24000+K`	|Augment				|Erasable		|Y		|I+1
|`12`	|DIM K		|		|QC = 3			|`26000+K`	|Diminish				|Erasable		|Y		|I+1
|`13`	|DCA K		|		|			|**`30001+K`**	|Double Clear and Add			|Any			|Y		|I+1
|`14`	|DCS K		|		|			|**`40001+K`**	|Double Clear and Subtract		|Any			|Y		|I+1
|	|DCS A		|DCOM		|			|`40001`	|					|			|		|
|`15`	|INDEX K	|NDX K		|			|`50000+K`	|Index Next Instruction			|Any			|Y		|I+1
|`16`	|SU K		|		|QC = 0			|`60000+K`	|Subtract				|Erasable		|Y		|I+1
|`16`	|BZMF K		|		|QC != 0		|`60000+K`	|Branch Zero or Minus to Fixed		|Fixed			|-		|**K, I+1**
|`17`	|MP K		|		|			|`70000+K`	|Multiply				|Any			|**NO**		|I+1
|	|MP A		|SQUARE		|			|`70000`	|					|			|		|
