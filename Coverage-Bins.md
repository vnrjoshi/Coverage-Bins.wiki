# Coverage Bins  

Coverpoint must be declared inside the covergroup, it can contain one or more coverage points. A coverage point can be an integral variable or an expression. Each coverage point is associated with “bins”.  

Coverage-point bin associates a name and a count with a sequence of value or a set of values transitions. If the bin selects a set of values, the count is incremented every time the coverage point matches one of the values in the set. If the bin selects a sequence of value transitions, the count is incremented every time the coverage point matches the entire sequence of value transitions.

* **Syntax:**   

      Coverpoint_name: coverpoint variable{bins bin 1 = {values};  
                                           ....  
                                           {bins bin N = {values};} 


* **Types of Bins**

1. Automatic or Implicit bins
2. Explicit bins
3. Transition bins
4. Wildcard bins
4. Ignore bins
5. Illegal bins  

Bins can be created implicitly(automatic) or explicitly.  

**1. Automatic or Implicit bins** 
 
While defining cover point, if you are not specifing any bins, then it creates automatic bins for cover points. The number of bins created can be controlled by `auto_bin_max` parameter. 



 

* **Syntax:**    
`Coverpoint_name: coverpoint variable;`

**2. Explicit bins**

`bins` keyword is used to declare the bins explicitly to a variable.  
 
Explicit bin creation is recommended method. Not all values are interesting or relevant in a cover point, so when an user knows the exact values going to cover, then an user can use explicit bins. Explicit bins are declared within curly braces { } along with the bins keyword followed by bin name and variable value/range, immediately after the coverpoint identifier.  

* **Syntax:**  
`Coverpoint_name: coverpoint variable{bins bin_name = {values};}` 


**3. Transition bins**  

Transitional functional point bin is used to examine the legal transitions of a value. SystemVerilog allows to specifies one or more sets of ordered value transitions of the coverage point.  

* **Syntax:**

         covergroup cg;
            c1: coverpoint a;   
              {   
              bins u[] = (value1=>value2);   
              }   
         endgroup  


**Type of Transitions:**

1. Single Value Transition  
2. Sequence Of Transitions  
3. Set Of Transitions  
4. Consecutive Repetitions  
5. Range Of Repetition  
6. Goto Repetition  
7. Non Consecutive Repetition  

**Single value transition:**  
Single value transition is specified as < value1 > => < value2 >

* **Syntax:**
  
           coverpoint_name: coverpoint variable {bins bin 1 = (value1 => value2);  
                                             ...    
                                             bins bin N = (value1 => value2);    

**Sequence of transition:**  
Sequence of transitions is specified as < value1 > => < value2 > => < value3 > => < value4 >

* **Syntax:**
     
           coverpoint_name: coverpoint variable {bins bin 1 = (value 1 => value 2 => value 3);
                                                ...
                                                 bins bin N = (value 1 => value 2 => value 3 => value 4);

**Set of transition:**  
The set of transitions is specified as <transition_set1> => <transition_set2>

* **Syntax:**

        coverpoint_name: coverpoint variable {bins bin 1[] = (transition_set 1 => transition_set 2);  

**Consecutive Repetitions:**  
The range of repetition is specified as <transition_value> [*< repeat_value >]   
 
* **Syntax:** 

         coverpoint_name: coverpoint variable {bins bin 1[] = (transition_value[*< return_value >]);  

**Range of repetition:**  
The range of repetition can be specified as <transition_value> [*<repeat_range>]   

* **Syntax:**  
  
        coverpoint_name: coverpoint variable {bins bin 1[] = (transition_value[*< return_value >]);  

**Goto repetition:**  

* **Syntax:**  

**Non-consecutive repetition:**  
The non-consecutive repetition can be specified as <transition_value> [= <repeat_range>]

* **Syntax:**  
  
         coverpoint_name: coverpoint variable {bins bin 1 = (transition_value[= < repeat_range >]=> value);  

**4. Wildcard bins**
 
 `wildcard` keyword is used for creating multiple states and transitions. In the expression, X, Z, or ? are considered as wildcards for 0 or 1. Wildcard bins can also be defined by transition bins.  

* **Syntax:**   
 
       wildcard bins p = {4’b11??};
      

**5. Ignore bins**

A set of values or transitions related to a coverage-point can be explicitly excluded from coverage by specifying them as ignore_bins.  

* **Syntax:**

      ignore_bins ivals = {value1, value3};    
      ignore_bins itrans = (value1=>value3=>value5);   

**6. Illegal bins** 

A set of values or transitions associated with a coverage-point can be marked as illegal by specifying them as illegal_bins. All values or transitions associated with illegal bins are excluded from coverage. If an illegal value or transition occurs, a runtime error is issued.  

* **Syntax:**

      illegal_bins bad_vals = {value1, value3, value4, value6};   
      illegal_bins bad_trans = (value2=>value1=>value9, value5=>value3);   

