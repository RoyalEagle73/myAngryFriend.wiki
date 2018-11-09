Program code contains functions for every tool and every repetitive work, File creation is one of the work.
As we know files are of three types acording to the tool to be used, i.e.

**a).CMD**
**b).VBS**
**c).BAT** 

To create different types of file different functions are used :
 
a)For **CMD**  files **createcmd** function

b)For **VBS**  files **createvbs**  function

c)For **BAT**  files **createbat**  function

For example, to create a bat file in write mode we do as following :
 
`void createbat(){`

`f = fopen("Virus.bat", "w");`

`}`

So, program code contains three functions named as `createbat()` `createvbs()` `createcmd()`.