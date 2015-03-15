Current BubbleApp UML Class Diagram:

![](http://yuml.me/e4378f5f)

yuml code:

`[DomainRoot]`
`[BubbleDocs|nextUID:int;nextSID:int][User|id:int;name:string;username:string;password:string]`
`[SpreadSheet|id:int;name:string;owner:string;data:LocalDate;linhas:int;colunas:int]`
`[Cell|pos_c:int;pos_l:int;isProtected:boolean]`
`[Content]`
`[FuncBin]`
`[FuncInt|intervall:string]`
`[Literal|value:int]`
`[Argument]`
`[Reference]-1[Cell]`
`[DomainRoot]0..1 root-0..1 BubbleDocs[BubbleDocs]`
`[BubbleDocs]0..1-0..*[SpreadSheet]`
`[BubbleDocs]0..1-0..*[User]`
`[User]O-0..*[SpreadSheet]`
`[User]1..* W-0..*[SpreadSheet]`
`[User]1..* R-0..*[SpreadSheet]`
`[SpreadSheet]1 - 0..*[Cell]`
`[Content]1[Cell]`
`[Content]^-[Argument]`
`[Argument]^-[Literal]`
`[Argument]^-[Reference]`
`[Content]^-[Function]`
`[Function]^-[FuncBin]`
`[Function]^-[FuncInt]`
`[FuncInt]^-[AVG]`
`[FuncInt]^-[PRD]`
`[FuncInt|intervalo:string]`
`[FuncBin] -1[Argument]`
`[FuncBin] -1[Argument]`
`[FuncBin]^-[ADD]`
`[FuncBin]^-[SUB]`
`[FuncBin]^-[MUL]`
`[FuncBin]^-[DIV]`