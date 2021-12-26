#### Naming conventions for local variables, global variables, constants and functions:
***
## Variables

*    Meaningful and understandable variable name helps anyone to understand the reason for using it.
*    It is better to avoid the use of digits in variable names.



### Local variables: 
-    **Local variables** should be named using **camel case lettering** starting with a small letter  

```java
int localData;
``` 

-    **Private variables** should also be named in **camel casing** format.

```java
private int localData;
``` 

-    **Protected variables** should also be named in **camel casing** format.

```java
protected int localData;
``` 

### Global variables: 
-    **Global variables** names should start with a capital letter 

```java
public int GlobalData;
```
*** 

## Constants: 
-    **Constant** names should be formed using capital letters only (e.g. **CONSDATA**)
***

## Class:
-    It should start with the uppercase letter.
-    It should be a noun such as Color, Button, System, Thread, etc.
-    Use appropriate words, instead of acronyms.

```java
public class Employee  
{  
//code snippet  
}  
```
***


## Interface 
-    It should start with the uppercase letter.(ie : PascalCasing)
-    It should be an adjective such as Runnable, Remote, ActionListener.
-    Use appropriate words, instead of acronyms. like : LogInViewInterface

```java 
interface Printable  
{  
//code snippet  
}  
```
***

## Method
-    The name of the function must describe the reason for using the function clearly and briefly
-    It should be named in **camel casing**
-    So our function should start with a verb.

```java
class Employee  
{  
    //method  
    void setName()  
    {  
        //code snippet  
    }  
}  
```
***

## Package

-    It should be a lowercase letter such as java, lang.
-    If the name contains multiple words, it should be separated by dots (.) such as java.util, java.lang.

```java
package com.javatpoint; //package  

class Employee  
{  
    //code snippet  
} 
``` 
***