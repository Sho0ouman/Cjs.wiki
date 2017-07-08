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
- [cjsConfig.reInit()](--cjsconfigreinit): changes the name of C object (the main object of Cjs).

### - C:
_C_ object is the main object of Cjs which offers all features of Cjs. _C_ object implements a singleton design pattern.   
#### Syntax:
    window.C;
#### Methods:
- [C.Function()](--cfunction): register or call a function with overloading feature.
***
## 2. Methods:
### - cjsConfig.reInit():
The _cjsConfig.reInit()_ method reassigns the main object of cjs from C to another variable defined by user. In this case C variable will be assigned to main cjs object;
#### Syntax:
       cjsConfig.reInit(newVariableName);
#### Parameters:
 _newVariableName_: is the new name wanted to be used instead of C.
#### Return value:
 undefined
#### Example:
    try {
        C.Function();
    }catch (e){
        window.cjsConfig.reInit('myObj');
    }
In the previous example, we make sure that _C_ object is assigned to _cjs_ main object. If _C_ is not assigned to _cjs_ main object (in case of _C_ object already has a value form another library, _cjs_ will fail to be assigned to _C_ variable), we will reassign _cjs_ main object to a new vairable _myObj_.
### - C.Function():
***
## 3. Errors: