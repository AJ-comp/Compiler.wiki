### Create Parsing History every files
> This chapter explains how to create parsing history every files. The parsing history shows how parsing is proceed so it can to check where the parsing error is fired and why the parsing error is fired. You have to read the manual for [Compiler basic configure](https://github.com/AJ-comp/Compiler/wiki/Configure-%7C-using-in-VS-Code) before read this.

To create parsing history we have to select option when parsing. if you execute a ajbuild console program directly you have to do as below.

1. Create solution and project and add project to solution. I will assume that you created project and solution as below. 
> if you don't know how to do this you have to read [this](https://github.com/AJ-comp/Compiler/wiki/Configure-%7C-using-in-VS-Code) first.

![image](https://user-images.githubusercontent.com/69152847/167750714-4b119f40-0067-43ba-a560-4d404c8b1e36.png) <br/>
![image](https://user-images.githubusercontent.com/69152847/167750832-1009433a-d897-48f1-86f3-3d4b83114d90.png)

2. Create main.aj (file name is not matter) in the project folder
3. Download the library source files and add it into project folder. the result project environment has to be as below.

![image](https://user-images.githubusercontent.com/69152847/167751597-669267e8-8987-4ca8-b4c4-963540d8ec10.png)

4. Good! Let's build through command "ajbuild build C:\ajtest --history".
5. After build you can see csv files in [ProjectPath]/bin/Debug/ folder as below.

![image](https://user-images.githubusercontent.com/69152847/167752332-5f39c7c2-c47b-4bfe-97a3-d574dc43773e.png)

6. Each csv file show parsing process for each file as below.

![image](https://user-images.githubusercontent.com/69152847/167752864-37d32d84-40d6-45e0-9167-8d965874e4fc.png)


***

If you use in VS Code, you have to configure tasks.json as below.

![image](https://user-images.githubusercontent.com/69152847/167757189-3d0ff6db-0901-4a8f-8fe1-f6a6b289ef94.png)

And build and it will create csv files in bin/Debug folder.

![image](https://user-images.githubusercontent.com/69152847/167757619-43104f43-c73e-40be-8999-4485ce8d2d6c.png)

> щ symbol is used as end marker symbol because $ symbol is expected to use.

Thank you for reading. if you have any problem inform me.