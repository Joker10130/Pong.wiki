# Java question 59130500209
1. Why is Java called the “Platform Independent Programming Language”?
> Java can run on any OS if it have Java Virtual Machine on that OS.

2. What is the difference between JDK and JRE?
> JDK is Java Development Kit, they have tools for creating program. JRE is Java Runtime Environment, it is JVM that run > > any java program including plug-in in browsers. 

3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”? 
> byte short int long float double char boolean.
> Autoboxing is a conversion of primitive data types into its equivalent wrapper type.
> Unboxing is an opposite operation to Autoboxing.

4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?
> Static means class variable, in order to make that class can mutual use in other object.

5. Why can’t you access “non-static variables” in the “static” context?
> Non-static variables belong to individual, so we can't access to static anyway.

6. What is a constructor? What does a “default constructor” look like?
> Method that initialize the object.
> Default constructor have no parameter inside.

7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
> s1 and s2 is not the same value even though it is the same word.
> s1 just about to declare new String but s2 is already declare and just change to new value.

8. What is the difference between the “==” operator and the “equals” method?
> equals is use for measuring String but == is use for number and boolean. 

9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
> StringBuider is not tread safe but StringBuffer is tread safe.

10. What is the difference between the “final” keyword and the “finally” keyword?
> Final is use to make a variable "unchangeable". Finally is use in a try/catch statement to execute code "always".  

11. What are Java’s “enum” classes?
> A special data type that enables for a variable to be a set of predefined constant.

12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?
> Collection, Set, List, or Map.