# **Typedef**    

Typedef used to create new identifiers from longer datatype specification. It  is similar to alias command. Typedef uses mainly in complex testbenches in System Verilog because it replaces the longer datatypes like int, byte ,real with identifiers in the code. Typedef uses in Class, Structure and  Enumeration to  make the declarations  easier.  
  
### **Syntax**  

typedef <base_type> <size> <type_name>;  

## **Typedef in Class**   

The main use of Typedef in class is that sometimes we use class variable before the declaration of the class itself. At that time it will cause some compile errors to the code. So avoid that compile errors , we can use 'typedef class variable' before the declaration of class itself.   
  
### **Syntax:**  

typedef class class_name;

### **Example:**  

### **Output:**  

![typedef class](https://user-images.githubusercontent.com/110484152/186602737-1d67bede-f186-4483-822b-cc8d808c1f21.png)


 

## **Typedef in Structure**  

Without Typedef, Structure may happen some compile errors in large complex testbenches. Typedef also provide declarations make more easier.  

### **Syntax:**    

typedef struct {   
         //Declaration of struct numbers     
         datatype name;  
         datatype name;  
         }structure_name;

### **Example:**  

### **Output:**  

![typestruct](https://user-images.githubusercontent.com/110484152/186602877-b8d33a64-3387-4ab1-b838-c4b3ec8129db.png)


## **Typedef in Enumeration**   

Typedef uses for when we need more than one variable to share the same enumeration values. Without Typedef we need to g  
 
###**Syntax**    

enum { <values> } <variable_name>;
   

### **Example**  

### **Output**    

The below figure shows the typedef with enum datatype  
![typeenum](https://user-images.githubusercontent.com/110484152/186602985-64dd1698-8a5d-4951-9a30-523acc0ad1bc.png)  

                                                        Fig 2 : Packed Structure  

The above output shows that enum datatype with typedef.If we didn't use typedef with enum

