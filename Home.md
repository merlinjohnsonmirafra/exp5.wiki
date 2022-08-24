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

## **Typedef in Enumeration**   

Typedef uses for when we need more than one variable to share the same enumeration values. Without Typedef we need to g  
 
###**Syntax**    

enum { <values> } <variable_name>;
   

### **Example**  

### **Output**

