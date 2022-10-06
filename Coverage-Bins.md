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

* **Example:**  
 
             module implicit_bin;  
             bit [2:0] a;  
    
             covergroup cov_grp;  
             c1 : coverpoint a;  
             endgroup  
    
             cov_grp cg = new();
  
             initial
             begin
             for(int i=1;i<=5;i++)
             begin
             a=$random;
             cg.sample();
             $display("a=%d, coverage = %0.2f %%",a,cg.get_inst_coverage());
             end
             end
             endmodule

* **Output:**  

![1 imp drawio (1)](https://user-images.githubusercontent.com/113421192/194387339-4a32456d-4e76-44fe-b80b-39e5e2f28fae.png)  

  
![1 imp drawio (5)](https://user-images.githubusercontent.com/113421192/194388611-c3e86b36-6a86-4fba-903d-eed35564e7b3.png)



**2. Explicit bins**

`bins` keyword is used to declare the bins explicitly to a variable.  
 
Explicit bin creation is recommended method. Not all values are interesting or relevant in a cover point, so when an user knows the exact values going to cover, then an user can use explicit bins. Explicit bins are declared within curly braces { } along with the bins keyword followed by bin name and variable value/range, immediately after the coverpoint identifier.  

* **Syntax:**  
`Coverpoint_name: coverpoint variable{bins bin_name = {values};}`  

* **Example:**  

       module explicit_bin;  
       bit [2:0] a;  
   
       covergroup cov_grp;  
       c1 : coverpoint a{  
                         bins b1={2};  
                         bins b2={3};  
                         }  
       endgroup  
   
       cov_grp cg = new();  
    
       initial  
       begin  
       for(int i=1;i<=5;i++)  
       begin  
       a=$random;  
       cg.sample();  
       $display("a=%d, coverage = %0.2f %%",a,cg.get_inst_coverage());  
       end    
       end    
       endmodule  
  
* **Output:**  
  
![1 imp drawio (6)](https://user-images.githubusercontent.com/113421192/194392701-2ca2e380-af70-4483-9bd5-3a9821a71ba6.png)

![1 imp drawio (7)](https://user-images.githubusercontent.com/113421192/194392730-c1b4a000-2d21-40fc-bdb6-c655d26d76b1.png)  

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

* **Example:**  

       module single_val_tran_bin;  
       bit [0:3] a;  
       bit [0:2] values[$]= '{1,2,3,4};    
       covergroup cov_grp;  
       c1 : coverpoint a{   
                         bins tran_1 = (1=>2);  
                         bins tran_2 = (3=>4);  
                        }  
      endgroup  
 
      cov_grp cg = new();  
   
      initial  
      begin  
      foreach(values[i])  
      begin  
      a=values[i];  
      cg.sample();  
      $display("val=%d, cov = %0.2f %%",a,cg.get_inst_coverage());  
      end  
      end  
      endmodule  

 
  
**Output:**  

![1 imp drawio (8)](https://user-images.githubusercontent.com/113421192/194398444-1e3954ab-28d3-4766-8ecf-6682aaf53f81.png)  

![1 imp drawio (9)](https://user-images.githubusercontent.com/113421192/194398500-5c95cd3e-1318-4df4-b691-8ae5ce37ba91.png)  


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

