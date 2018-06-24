crockford.com -- java script

kangax - github - browser support for ES 6

exploringjs.com
developer.mozilla.com
javascript.info

node, npm

visual studio code

JSRE (Js runtime env in server side) - node.js
Browser (Js client runtime env)

functional programming lang + Oops

No compilation therefore dynamic

Mic Sof introduced typing - typescript

IO operations non-blocking

No threading - single threading concepts - but concurrent

Client: JsRE engines
chrome - v8 (C++)
Firefox - rhino /spider (java)
IE/Edge -chakra
safari - nitro

Server side JsRE engines
JVM 
node.js - v8


ECMASecript spec - Js specification
ES6 latest specification

npm

live-server - server side java script for loading  html file


topics :

variables
scopes
functional programing
oops


Datatypes:

prims :
syntax :
var varNmae ='dkghk';

Dynamic - based on value assigned, datatype is determined

 falsy values - false, 0, "", null, undefined, not assigned numbers,

String :- "priya" or 'priya'
numbers :- 6 or 6.0
boolean :
undefined - default value / default type

references :
- no classes
-any function is a class
- class in ES6

Naming conv : starts with Caps 
syntax : var varname = new Object();

-all js objects are extensible
- default return value is undefined
eg :
****************
var obj = new Object();

obj.prop = "dfgj";

obj.funcProp = function() {
blah,blah
}


or

var obj= {
prop : "dfgj";

funcProp : function() {
blah,blah
}
}
******************
var arr = new Array();

arr.push("gdgs");

or var arr ={"dgdsg", "gdghds"};
************
var regExp = new RegExp('\\d{4}');

or var regExp  =/\d{4}/

*********************

var add = new Function(n1);

or function newAdd() {
}

*****

var person = {
name:'grg';
'home-address': "chennai"
};

accessing: 
person.name

person['home-address']

****
scope :

- main function behind screen - has global scope
-phases :

creation
execution


-- can declare same variable more than once in same scope

-- no block scope bfore ES6


-- let / const in ES6

-- let varaibles will never be hoisted

--let variables donot allow re-declaration

--let block scope

--let / const - mutable / immutable
-- 



js functions maintain state

--treat fucntion as values /objects : functional programming

(store, pass & return)


- fucntion declaration 

named function
hoisted while creation
hoisted with fucntion-obj
can call before declaration within scope

-function expression

anonymous function
created at execution
can cal after expression


principles: 

fucntions are values
js - function params are optional
typescript - function params are mand

-- store
eg:
function test() {
};

var funcVar = test;
funcVar();

--pass

function greet(f) {
f();
}

--return
eg:

function returnFunc() {

var funcVar = function {

console.log("hello");
}
return funcVar ;
}


-default parm 'arguments'

--no overload but overwrite in js


default values, rest params


 -- function closures 

functions within another function /inner functions - function which can access parent scope var even after parent scope is executed
() ;

self executable function pattern /IIFE - singleton

"use strict" - strict mode -eg., undeclared var usage

-- function binding

binding objects to functions (a.ka methods)

--static function binding 
--dynamic function binding (call  or apply or bind)

OOPs:

function - to create classes

eg :

function Person() {
}

prototype -parent object - to avoid duplicate 

ES- 6 : class, constructor


type script

npm install -g typescript --> typescript compiler

_________________________________________
Angular components based arch:
   - template / html page
   - components 
   - css
   - ng g c component-name

Templates:
   - Form templates (UI logic)
   - Reactive templates (Component logic)
       - FormGroup /FormcontrolName
       - Formbuilders

Angular Services:
   - @Injectable
   - Separated from the UI and back end
   - ng g s servicename

Routing:
    - no direct UI path
    - for page loading / forward / backward/ browser history
  

Resolvers:
 
 - ng g r resolverservicename


-- bootstrap for css
-- kindoUI / primefaces for third party angular UI components - install and import
-- angular CLI
-- font awesome for fonts
--loopback (JS) /springboot (Java) for creating server side 