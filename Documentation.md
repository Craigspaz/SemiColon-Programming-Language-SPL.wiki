Welcome to the CraigLanguage wiki!


## How do declare a variable

```
var x;
var y = "Hello World";
```

## How to use comments
```
// Comments start with "//" and end with a semi colon just like every other line;
// If the line starts with "//" the entire line is ignored and you do not need to 
// include the ";" because the entire line is ignored
```

## How to make a for loop
```
for(var i = 0; i < 5; i = i + 1);
    Print("This will print 5 times");
endloop;
```

## How to make a while loop
```
var counter = 0;
while(counter < 5);
    Print("This will print 5 times");
endloop;
```

## How to make an if statement
```
if(x > y);
    Print("X is greater than Y");
else if(x < y);
    Print("X is less than Y");
else;
    Print("X equals Y");
endif;
```
## How to declare a function
```
function foo(var x);
    Print(x);
endfunc;
```

## How to call a function
```
function foo(var x);
    Print(x);
endfunc;

var k = "Hello";
foo(k);
```

## How to use the address of operator (similar to the c programming language)
```
var x = 25;
var y = @x; //This sets y to the memory address of x;
```

## How to de-reference a variable
```
var x = 25;
var y = @x;
Print(~y); // Prints out the memory address of x;
```

## How to get a value out of a function (NOTE: There are no return values)
```
function bar(var result, var value);
    var y = value * 5;
    ~result = y;
endfunc;
```