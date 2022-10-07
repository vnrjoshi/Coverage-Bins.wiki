# Coverage Bins  

Coverpoint must be declared inside the cover group, it can contain one or more coverage points. A coverage point can be an integral variable or an expression. Each coverage point is associated with “bins”.  

Coverage-point bin associates a name and a count with a sequence of values or a set of values transitions. If the bin selects a set of values, the count is incremented every time the coverage point matches one of the values in the set. If the bin selects a sequence of value transitions, the count is incremented every time the coverage point matches the entire sequence of value transitions.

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
 
While defining cover points, if you are not specifying any bins, then it creates automatic bins for cover points. The number of bins created can be controlled by `auto_bin_max` parameter. 

* **Syntax:**    
`Coverpoint_name: coverpoint variable;`

* **Example:**  
Let's take an example of an implicit bin for better understanding.  
 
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

Here variable 'a' can have 8 values that are [0-7]. Here automatic bins are created. 

* **Output:**  
The below figure shows the output of the implicit bin.
  
![1 imp drawio (1)](https://user-images.githubusercontent.com/113421192/194387339-4a32456d-4e76-44fe-b80b-39e5e2f28fae.png)    

![1 imp drawio (5)](https://user-images.githubusercontent.com/113421192/194388611-c3e86b36-6a86-4fba-903d-eed35564e7b3.png)

Here bins will be automatically created, since it has 8 values 8 bins will be created.
* During 1st iteration a=4, coverage of c1 is (1/8)*100 = 12.50%.  
* During 2nd iteration a=1, coverage of c1 is (2/8)*100 = 25%. (because in the previous iteration one value has been covered so in this iteration we will consider as 2)
* During 3rd iteration a=1, coverage of c1 is (2/8)*100 = 25% (because a=1 is already covered).
* During 4th iteration a=3, coverage of c1 is (3/8)*100 = 37.50%.
* During 5th iteration a=5, coverage of c1 is (4/8)*100 = 50%.


**2. Explicit bins**

The `bins` keyword is used to declare the bins explicitly to a variable.  
 
Explicit bin creation is recommended method. Not all values are interesting or relevant in a cover point, so when a user knows the exact values going to cover, then a user can use explicit bins. Explicit bins are declared within curly braces { } along with the bins keyword followed by bin name and variable value/range, immediately after the coverpoint identifier.  

* **Syntax:**  
`Coverpoint_name: coverpoint variable{bins bin_name = {values};}`  

* **Example:**  
Let's take an example of an explicit bin for better understanding.  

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
  
Here variable 'a' can have 8 values that are [0-7], for 'a' variable c1 is the cover-point which has two bins- b1=2 and b2=3.      
When 'a' gets any of this bin value that particular bin is considered a hit.  


* **Output:**  
The below figure shows the output of the explicit bin.   
  
![1 imp drawio (6)](https://user-images.githubusercontent.com/113421192/194392701-2ca2e380-af70-4483-9bd5-3a9821a71ba6.png)

![1 imp drawio (7)](https://user-images.githubusercontent.com/113421192/194392730-c1b4a000-2d21-40fc-bdb6-c655d26d76b1.png)  

The denominator depends on the number of bins, since only 2 bins are given here so the denominator is considered as 2.  
* During 1st iteration a=4, coverage of b1 is (0/1)*100=0% and b2 is (0/1)=0%, so the average of b1 and b2 is the coverage of c1 that is (0/1+0/1)*100=0%.          
* During 2nd iteration a=1, coverage of b1 is (0/1)*100=0% and b2 is (0/1)=0%, so the average of b1 and b2 is the coverage of c1 that is (0/1+0/1)*100=0%.              
* During 3rd iteration a=1, coverage of b1 is (0/1)*100=0% and b2 is (0/1)=0%, so the average of b1 and b2 is the coverage of c1 that is (0/1+0/1)*100=0%.            
* During 4th iteration a=3, coverage of b1 is (0/1)*100=0% and b2 is (1/1)*100=100%, so the average of b1 and b2 is the coverage of c1 that is (0/1+1/1)*100=50%.  
* During 5th iteration a=5, coverage of b1 is (0/1)*100=0% and b2 is (0/1)=0%, so the average of b1 and b2 is the coverage of c1 that is (0/1+0/1)*100=50%.  
            
**3. Transition bins**  

A transitional functional point bin is used to examine the legal transitions of a value. SystemVerilog allows specifies one or more sets of ordered value transitions of the coverage point.  

* **Syntax:**

         covergroup cg;
            c1: coverpoint a;   
              {   
              bins u[] = (value1=>value2);   
              }   
           


**Type of Transitions:**

1. Single Value Transition  
2. Sequence Of Transitions  
3. Set Of Transitions  
4. Consecutive Repetitions  
5. Range Of Repetition  
6. Goto Repetition  
7. Non Consecutive Repetition  

**Single value transition:**  
Single value transition is specified as < value1 > => < value2 >,value 1 is followed bt value 2.

* **Syntax:**
  
           coverpoint_name: coverpoint variable {bins bin 1 = (value1 => value2);  
                                             ...    
                                             bins bin N = (value1 => value2); } 

* **Example:**  
Let's take an example of a single value transition bin for better understanding.    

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

 In the above example for the 'a' variable, there are two bins trans_1 and trans_2. 2 bins were created for covering the transition of 'a', from 1 to 2 and 3 to 4.  
  
**Output:**  
The below figure shows the output of the single value transition bin. 

![1 imp drawio (8)](https://user-images.githubusercontent.com/113421192/194398444-1e3954ab-28d3-4766-8ecf-6682aaf53f81.png)  

![1 imp drawio (9)](https://user-images.githubusercontent.com/113421192/194398500-5c95cd3e-1318-4df4-b691-8ae5ce37ba91.png)  

* When val=1 then the coverage will be 0% (because still there is no transition completed)
* When val=2 then the coverage will be 50% (because the transition from 1 to 2 of trans_1 has been completed that is 100, so the average of val 1 and val 2 is 50%)
* When val=3 then the coverage will be 50% (because still there is no transition, so it takes the coverage of the previous one)
* When val=4 then the coverage will be 100% (because the transition from 3 to 4 of trans_2 has been completed)


**Sequence of transition:**  
Sequence of transitions is specified as < value1 > => < value2 > => < value3 > => < value4 >, value 1 is followed by value 2, followed by value 3 and followed by value 4.  

* **Syntax:**
     
           coverpoint_name: coverpoint variable {bins bin 1 = (value 1 => value 2 => value 3);
                                                ...
                                                 bins bin N = (value 1 => value 2 => value 3 => value 4); } 

* **Example:**  
Let's take an example of a sequence of transition bins for better understanding.  
 
        module sequence_of_trans_bin;  
        bit [0:2] a;  
        bit [0:2] values[$] = '{1,2,3,4};  
    
        covergroup cov_grp;  
        c1 : coverpoint a {  
                           bins tran_1 = (1=>2=>3);  
                           //bins tran_2 = (1=>2=>4);  
                          }
   
       endgroup  
   
       cov_grp cg = new();  
       initial  
       begin  
       foreach(values[i])  
       begin  
       a  = values[i];  
       cg.sample();  
       $display("val=%d,cov = %.2f %%",a,cg.get_inst_coverage());  
       end  
       end  
       endmodule  

In the above example, 2 bins are created for covering the transition of point 'a' from 1 to 2 to 3 and another for 1 to 2 to 4. 

* **Output:**  
The below figure shows the output of the sequence of transition bin.  
 
![vv drawio](https://user-images.githubusercontent.com/113421192/194469882-4ae63d69-852e-469a-bc97-2c9022952fb5.png)  

![vv drawio (1)](https://user-images.githubusercontent.com/113421192/194469971-c19d611d-f6cd-4619-89d9-d3f7288c6a78.png)



**Set of transition:**  
The set of transitions is specified as <transition_set1> => <transition_set2>

* **Syntax:**

        coverpoint_name: coverpoint variable {bins bin 1[] = (transition_set 1 => transition_set 2); }



* **Example:**  
Let's take an example of a set of transition bins for better understanding.  

        module set_of_trans_bin;
        bit [0:3] a;
        bit [0:2] values[$]= '{1,2,3,4,5};
 
        covergroup cov_grp;
        c1 : coverpoint a {
                          bins tran_1 = (1,2=>3,4);
                          bins tran_2 = (3,4=>5);
                          bins tran_3 = (1,3=>4);
                          }
 
        endgroup
 
        cov_grp cg = new();
        initial
        begin
        foreach(values[i])
        begin
        a = values[i];
        cg.sample();
        $display("val=%d,cov = %.2f %%",a,cg.get_inst_coverage());
        end
        end
        endmodule  
  
In the above example, bin trans creates 3 bin for covering 1=>3, 2=>3, 1=>4, 2=>4, 3=>5, 4=>5 and 3=>4. .

* **Output:**  
The below figure shows the output of the set of a transition bins. 

![vv drawio (2)](https://user-images.githubusercontent.com/113421192/194472766-83f90add-d130-4522-8377-76d80c1d4575.png)  

![vv drawio (3)](https://user-images.githubusercontent.com/113421192/194472799-2f97b883-7b73-429d-bc53-bf56b4da2bae.png)

When val=1, the coverage will be 0% (because still the bin transition is not completed)  
When val=2, the coverage will be 0% (because still the bin transition is not completed)  
When val=3, the coverage will be 33.33% (because the bin transition is completed)
When val=4, the coverage will be 66.67% (because the bin transition is completed)  
When val=5, the coverage will be 100% (because the bin transition is completed)


**Consecutive Repetitions:**  
The range of repetition is specified as <transition_value> [*< repeat_value >]   
 
* **Syntax:** 

         coverpoint_name: coverpoint variable {bins bin 1[] = (transition_value[*< return_value >]); }

* **Example:**  
Let's take an example of consecutive repetitions bin for better understanding.  

       module consec_repeat_bin;  
       bit [0:3] a;  
       bit [0:2] values[$]= '{2,2,4,4,4};  
    
       covergroup cov_grp;  
       c1 : coverpoint a {  
                          bins tran_1 = (2[*2]);
                          bins tran_2 = (4[*3]);
                         }
 
       endgroup
 
       cov_grp cg = new();
       initial
       begin
       foreach(values[i])
       begin
       a = values[i];
       cg.sample();
       $display("val=%d,cov = %.2f %%",a,cg.get_inst_coverage());
       end
       end
       endmodule  

Here, trans_item is repeated for repeat_range times, that is 2[*2] is the same as 2=>2 and 4[*3] is the same as 4=>4=>4.  
 
 * **Output:**  
The below figure shows the output of the consecutive repetitions bin.  

![vv drawio (10)](https://user-images.githubusercontent.com/113421192/194485387-ab87a046-64e7-49df-8945-efee45f2b53f.png)

![vv drawio (11)](https://user-images.githubusercontent.com/113421192/194485414-bd751b43-c18e-484d-a311-2aee41e9669a.png)


**Range of repetition:**   
The range of repetition can be specified as <transition_value> [*<repeat_range>]   

* **Syntax:**  
  
        coverpoint_name: coverpoint variable {bins bin 1[] = (transition_value[*< return_value >]); }  

* **Example:**  
Let's take an example of a range of repetitions bin for better understanding.  

        module range_of_repeat_bin;  
        bit [0:3] a;  
        bit [0:2] values[$]= '{2,3,2,2,2,2,4,4};  
    
        covergroup cov_grp;  
        c1 : coverpoint a {  
                           bins tran_1 = (2[*3:5]);
                           bins tran_2 = (4[*3]);
                           }  
   
        endgroup  
        cov_grp cg = new();  
        initial  
        begin  
        foreach(values[i])  
        begin  
        a = values[i];  
        cg.sample();  
        $display("val=%d,cov = %.2f %%",a,cg.get_inst_coverage());  
        end    
        end  
        endmodule  

An example of a range of repetition is 2 [* 3:5] is the same as 2=>2=>2, 2=>2=>2=>2, 2=>2=>2=>2=> 

 
* **Output:**   
The below figure shows the output of the range of repetitions bin.   

![vv drawio (12)](https://user-images.githubusercontent.com/113421192/194486948-65cf1469-1452-48a5-87f1-7a513b1fcdd0.png)

![vv drawio (13)](https://user-images.githubusercontent.com/113421192/194486973-fbf9b6dc-6d22-4214-b554-226e9644ab51.png)
  

**Goto repetition:**    
The goto repetition is specified using trans_item [-> repeat_range].  
Repeat_range is specified for the required number of occurrences of a particular value. Any number of sample points can occur before the first occurrence of the specified value and any number of sample points can occur between each occurrence of the specified value. The transition following the goto repetition must immediately follow the last occurrence of the repetition.  

* **Syntax:**  
       coverpoint_name: cover-point variable {bins bin 1[] = (transition_item[->repeat_range]); }  

* **Example:**  
Let's take an example of the goto repetitions bin for better understanding. 

       module goto_repeat_bin;  
       bit [0:3] a;  
       bit [0:2] values[$]= '{1,2,3,4,3,4,2,3,4,5};  
       covergroup cov_grp;  
       c1 : coverpoint a {  
                         bins tran_1 = (1=>4[->3]=>5);  
                         //bins tran_2 = (1=>3[=3]=>4);  
                         }   
       endgroup  
   
       cov_grp cg = new();  
       initial  
       begin  
       foreach(values[i])  
       begin  
       a = values[i];  
       cg.sample();  
       $display("val=%d,cov = %.2f %%",a,cg.get_inst_coverage());  
       end  
       end  
       endmodule  


* **Output:**  
The below figure shows the output of the goto repetitions bin.  

![vv drawio (14)](https://user-images.githubusercontent.com/113421192/194492662-93fdcbdb-240e-4a32-bd22-28b5445ddd4a.png)

![vv drawio (15)](https://user-images.githubusercontent.com/113421192/194492726-bacb44cb-c4a5-4b98-8289-5fb79b7ddef9.png)


**Non-consecutive repetition:**  
The non-consecutive repetition can be specified as <transition_value> [= <repeat_range>]

* **Syntax:**  
  
         coverpoint_name: coverpoint variable {bins bin 1 = (transition_value[= < repeat_range >]=> value); }
   

**4. Wildcard bins**
 
 The `wildcard` keyword is used for creating multiple states and transitions. In the expression, X, Z, or ? are considered wildcards for 0 or 1. Wildcard bins can also be defined as transition bins.  

* **Syntax:**   
 
       wildcard bins p = {4’b11??};  

* **Example:**  
Let's take an example of a wildcard bin for better understanding.   

      module wildcard_bin;  
      bit [0:3] a;  
      bit [0:3] values[$]= '{4'b1000,4'b1001,4'b1010,4'b1011};  
  
      covergroup cov_grp;  
      c1 : coverpoint a {  
                         wildcard bins b1 ={4'b100x};  
                         wildcard bins b2 ={4'b101x};  
                        } 
      endgroup  
 
      cov_grp cg = new();
      initial  
      begin  
      foreach(values[i])  
      begin  
      a = values[i];  
      cg.sample();  
      $display("val=%d,cov = %.2f %%",a,cg.get_inst_coverage());  
      end  
      end  
      endmodule  
  

* **Output:**  
The below figure shows the output of the wildcard bin.  

![vv drawio (8)](https://user-images.githubusercontent.com/113421192/194482933-15152cf5-8397-4bd5-b534-a0968b6eda13.png)  

![vv drawio (9)](https://user-images.githubusercontent.com/113421192/194482962-00a9cc0a-e338-44a2-85a1-577b284f5ab4.png)  

      
**5. Ignore bins**  
A set of values or transitions related to a coverage point can be explicitly excluded from coverage by specifying them as ignore_bins.  

* **Syntax:**

      ignore_bins ivals = {value1, value3};    
      ignore_bins itrans = (value1=>value3=>value5); }  

* **Example:**  
Let's take the example of ignore bin for better understanding.  

       module ignore_bin;  
       bit [0:1] a;  
       bit [0:1] values[$]= '{0,1,2,3};  
   
       covergroup cov_grp;  
       c1 : coverpoint a {  
                         ignore_bins b1 ={1,2};  
                         }  
 
       endgroup  
   
       cov_grp cg = new();  
       initial  
       begin  
       foreach(values[i])  
       begin  
       a = values[i];  
       cg.sample();  
       $display("val=%d,cov = %.2f %%",a,cg.get_inst_coverage());  
       end  
       end  
       endmodule  

In the above example, the total possible values for 'a' are 0 to 7. Ignore_bins specified to ignored values 1 and 2. So the Expected values are 0 and 3. Out of these expected values, only 0 and 3 are generated.  

* **Output:**  
The below figure shows the output of the ignore bin.    

![vv drawio (6)](https://user-images.githubusercontent.com/113421192/194480564-eb6a7aa4-b944-4543-b2a0-e2b1a052fda9.png)

![vv drawio (7)](https://user-images.githubusercontent.com/113421192/194480579-0c8a7cb8-902b-49ff-bdbd-6f6420e7796b.png)   

In the above example value 1 and value 2 are considered to be ignored that is whenever 'a' hits that value it will take the previous coverage.  
* When a = 0, covearge of c1 is (1/2)*100= 50% (value 0 is not ignored)   
* When a = 1, covearge of c1 = 50% (value 1 is ignored, it takes previous coverage)   
* When a = 2, covearge of c1 = 50% (value 2 is ignored, it takes previous coverage)   
* When a = 3, covearge of c1 is (2/2)*100= 100% (value 3 is not ignored)    
  

**6. Illegal bins** 

A set of values or transitions associated with a coverage point can be marked as illegal by specifying them as illegal_bins. All values or transitions associated with illegal bins are excluded from coverage. If an illegal value or transition occurs, a runtime error is issued.  

* **Syntax:**

      illegal_bins bad_vals = {value1, value3, value4, value6};   
      illegal_bins bad_trans = (value2=>value1=>value9, value5=>value3); }  

* **Example:**    
Let's take an example of an illegal bin for better understanding.    

       module illegal;  
       bit [0:2] y;  
       bit [0:2] values[$]= '{1,6,3,7,3,4,3,5};  
    
       covergroup cg;  
       cover_point_y : coverpoint y {illegal_bins b1 = {7};  
                                    }  
  
       endgroup  
  
       cg cg_inst = new();  
       initial  
       begin  
       foreach(values[i])  
       begin  
       y = values[i];  
   
       cg_inst.sample();  
   
       $display("val =%d, cov = %0.2f %%",y,cg_inst.get_inst_coverage());  
       end  
       end      
       endmodule  

* **Output:**  
The below figure shows the output of the illegal bin.  

![vv drawio (4)](https://user-images.githubusercontent.com/113421192/194478449-cd29092d-5f66-4a31-ac77-8f58f0748bc8.png)  

![vv drawio (5)](https://user-images.githubusercontent.com/113421192/194478484-7fa4f21d-e7d2-4e96-a27d-0e3a80b7ff7f.png)    

In the above example value 7 is considered to be illegal, so when value 7 is hit we will get an error as "Illegal state bin was hit ay value=1". 

