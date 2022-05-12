### Create files for analysis
This chapter explains how to create the files for analysis.
The kind of files for analysis consist of as below.
1. Canonical table (shows canonical relation)
2. Ambiguity check (shows where shift-reduce or reduce-reduce conflict is fired.)
3. Grammar expression (shows grammar as EBNF format)
4. First-follow value (shows first-follow value for symbol in grammar)
5. Parsing table (shows how parsing to process for specified symbol)

***

To create files for analysis you have to use ajutil program. if you execute a ajutil console program directly you have to do as below.
> I assume you already read the manual for [Compiler basic configure](https://github.com/AJ-comp/Compiler) before read this.

1. Build CommandPrompt.Util project.
2. Follow the sequence of [this page](https://github.com/AJ-comp/Compiler). (I assume your solution path is "C:/ajtest".)
3. Add the path of ajutil to the environment variable. ajutil program is created after build CommandPrompt.Util project.
4. Check whether ajutil is executed as below.

![image](https://user-images.githubusercontent.com/69152847/168001285-1e6f88bd-cfee-479f-a1ad-95a85f9b2055.png)

5. If ajutil is executed then execute the command "ajutil print C:\ajtest\bin\Analysis" as below.

![image](https://user-images.githubusercontent.com/69152847/168009771-687a32e2-74d4-4500-9972-523fea410c57.png)

6. The result the parsing analysis files is created to path "C:\ajtest\bin\Analysis" as below.

![image](https://user-images.githubusercontent.com/69152847/168009484-a2bf3543-e37d-4dff-9943-7a440634f703.png)

***

If you want to configure in VS Code unlock comment in tasks.json as below.

![image](https://user-images.githubusercontent.com/69152847/168008259-f00fbc18-213f-48c8-9058-ad8fea07c0fd.png)

Ok, and if you build then it will be created the parsing analysis files as below.

![image](https://user-images.githubusercontent.com/69152847/168010094-ab885a84-f781-4a64-a20c-a1323c362136.png)

Thank you for reading if you have a problem please contact me.
