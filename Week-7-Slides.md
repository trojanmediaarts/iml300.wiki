<!-- $theme: gaia -->

<!-- page_number: true -->
<!-- *page_number: false -->
<!-- *template: invert -->

IML 300 Reading and Writing the Web
====
## Programming Logic 
### Meeting 7:    10.06.16

---

## Agenda
1. Lecture  
  * Logic  
  * Review flow charts  
  * Looping  

2. Workshop
     * Our first javascript 😈 

---

## Programming and Logic

In order to turn the computer from being a very fast and sharp pencil into a machine that can "think" we have to learn to teach the computer how to think.  

Thinking in programming is akin to learning logic.  So, our challenge is to learn the logic of what we want to accomplish and then impart this logic to the computer.

---

## Basics of Logic

Predicates
### AND



---

#  ```if else```

---

## Flow Diagram Patterns
#### ```if --> else```

![70% center](images/if_conditional.png)

---

#### ```if --> else```

![70% center](images/if_else_code.png)

---

#### ```if,  else```
![60% center](images/if_conditional.png)
``` Javascript
if( /* a boolean statement or expression */ ){ 
// some code if the boolean is true  
} else {
  // some code if the boolean is false
}
```

---

#  ```while```

---

## Flow Diagram Patterns
#### ```while```

![70% center](images/while.png)

---

#### ```while```

![70% center](images/while_code.png)


---

#### ```while```
![60% center](images/while.png)
``` Javascript
while( /* a boolean statement or expression */ ) { 
// some code if the boolean is true  
} 

//pick up here when the boolean is false
```

---

#  ```for```

---
## Flow Diagram Patterns
#### ```for```

![70% center](images/for.png)

---

#### ```for```

![70% center](images/for_code.png)

---


#### ```for```
![60% center](images/while.png)
``` Javascript
for( var counter; counter <=> limit; counter change){ 
// code to execute while counter is within limits
// javascript will take care of changing the counter
} 
//pick up here when the counter is done
```

---

#  ```do while```

---


## Flow Diagram Patterns
#### ```do --> while```

![70% center](images/do-while.png)

---
#### ```do --> while```

![70% center](images/do-while_code.png)

---

#### ```do --> while```
![60% center](images/do-while.png)
``` Javascript
do {
	// run this once and then check boolean  
	// keep running if boolean is true
 } while( /* a boolean statement or expression */ ) 
//pick up here when the boolean is false
```

---

#  ```if elseif else```

---

## Flow Diagram Patterns
#### ```if --> else if --> else```

![70% center](images/if_elseif.png)

---

#### ```if --> else if --> else```

![70% center](images/if_elseif_code.png)

---
#### ```if --> else if --> else```

```javascript
if( /* a boolean statement or expression */ ){
  // some code if the boolean is true 
} else if(/* a boolean statement or expression */) {
  // some code if this boolean is true 
} else if (.... {
} else {
  // execute if none of the other conditions are met
}

```
---

## Data Types

---

## Data Types

* Boolean
* Null  *(var does not exist)*
* Undefined *(var exists but does not have a value)*
* Number
* String
* Symbol ( new )
* Object

