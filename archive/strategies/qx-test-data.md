# QXTestData

`QXTestData.cs` is an expression harness. It loads indicator and condition definitions from
a strategy JSON document and on every bar prints whether each entry/exit condition would
fire — with the real order code living in unreachable branches. It verifies that strategy
expressions evaluate correctly before you bet real logic on them.