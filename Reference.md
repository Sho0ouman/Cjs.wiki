# Reference
  This is a reference for all contents (objects, methods, etc) of Cjs. 

## Table of Contents:
1. [Objects](#1-objects).
2. [Methods](#2-methods).
3. [Errors](#3-errors).

***
## 1. Objects:
### - cjsConfig:
_cjsConfig_ object allows to configure **C** object.
#### Syntax:
    window.cjsConfig;
#### Methods:
- [cjsConfig.reInit()](#--cjsconfigreinit): changes the name of C object (the main object of Cjs).

### - C:
_C_ object is the main object of Cjs which offers all features of Cjs. _C_ object implements a singleton design pattern.   
#### Syntax:
    window.C;
#### Methods:
- [C.Function()](#--cfunction): register or call a function with overloading feature.
***
## 2. Methods:
### - cjsConfig.reInit():
The _cjsConfig.reInit()_ method reassigns the main object of _cjs_ from C to another variable defined by user. In this case _C_ variable will be assigned to main _cjs_ object;
#### Syntax:
    cjsConfig.reInit(newVariableName);
#### Parameters:
* _newVariableName_ (string): is the new name wanted to be used instead of _C_.
#### Return value:
* undefined
#### Example:
    try {
        C.Function();
    }catch (e){
        window.cjsConfig.reInit('myObj');
    }
In the previous example, we make sure that _C_ object is assigned to _cjs_ main object. If _C_ is not assigned to _cjs_ main object (in case of _C_ object already has a value form another library, _cjs_ will fail to be assigned to _C_ variable), we will reassign _cjs_ main object to a new vairable _myObj_.
### - C.Function():
The _C.Function()_ method registers a function to cjs with a specific name, overload, return type and its body (callback function). Also the same method call any registered function by its name and parameters.
#### Syntax:
    To register: C.Function(functionName,overloadings,returnType,callback);
    To call: C.Function(functionName,params);
#### Parameters:
* _functionName_ (string): the name of function want to be registered or called. Cjs accepts reserved keyword as functionName.
* _overloadings_ (string []): the value types of function parameters to implement the required overloading. The 
supported types are: ["string", "number", "date", "boolean", "array", "object", "function", "regexp", "symbol", 
"error", "null", "undefined"]. The max length of overloading array is 100.  
* _returnType_ (string): the expected type to be returned from this function (void or any one of previous supported 
types).
* _callback_ (function): the body of the function which should take the same number of overloading array.
* _params_ ([]): array of values to be passed to the function.
#### Return value:
* In registration: cjs main object.
* In calling: the return value of the function. 
#### Example:
Registration syntax:
`    C.Function('greet',[],'void',function(){`
        `console.log('Hello Cjs');`
    `})`
    `.Function('greet',['string'],'void',function(name){`
        `console.log('Hello ' + name);`
    `})`
    `.Function('greet',['string','string'],'void',function(greetWord,name){`
        `console.log(greetWord + " " + name);`
    `});`
Calling syntax:
`    C.Function('greet'); or C.Function('greet',[]); ===> 'Hello Cjs'`
    `C.Function('greet',['World']); ===> 'Hello World'`
    `C.Function('greet',['Hi','John']); ===> 'Hi John'`
***
## 3. Errors: