## How to use

```c++
tableprinter tp(&std::cout, "表头");
tp.addColumn("中文列", 30);
tp.addColumn("English Column", 30);
tp.addColumn("中English混合", 30);
tp.setAlign(tableprinter::center);
tp.printHeader();
	
tp << "中文" << "English" << 1234;
tp << tableprinter::left << "中文" << "English" << 1234;
tp << tableprinter::right << "中文" << "English" << 1234;
tp << "中文" << "English" << 1234;
tp.printFooter();
```

It will print:  
```
+--------------------------------------------------------------------------------------------+
|                                            表头                                            |
+--------------------------------------------------------------------------------------------+
|            中文列            |        English Column        |        中English混合         |
+--------------------------------------------------------------------------------------------+
|             中文             |           English            |                          1234|
|中文                          |English                       |1234                          |
|                          中文|                       English|                          1234|
|                          中文|                       English|                          1234|
+--------------------------------------------------------------------------------------------+
```