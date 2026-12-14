wrapper class la string use panni addition:

\------------------------------------------

import java.util.Scanner;



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       Scanner sc = new Scanner(System.in);

&#x20;

&#x20;       System.out.print("Enter a : ");

&#x20;       String a = sc.next();

&#x20;

&#x20;       System.out.print("Enter b : ");

&#x20;       String b = sc.next();

&#x20;

&#x20;       int Ans =Integer.parseInt(a)  + Integer.parseInt(b);

&#x20;       System.out.println("Answer is : " + Ans);

&#x20;

&#x20;       sc.close();

&#x20;   }

}



output:



Enter a : 5

Enter b : 7

Answer is : 12





\----------------------------------------------------------------------------------



import java.util.Scanner;



class Main {

&#x20;   public static void main(String args\[]) { // Step 1

&#x20;       Scanner sc = new Scanner(System.in);

&#x20;       System.out.println(Integer.sum(10, 20));

&#x20;       System.out.println(Integer.max(10, 20));

&#x20;       System.out.println(Integer.min(10, 20));

&#x20;   }

}



output:





30

20

10



\-------------------------------------------------------------------------------------



import java.util.Scanner;



class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       int arr\[]\[]={{1\*1,1\*2,1\*3},{2\*1,2\*2,2\*3},{3\*1,3\*2,3\*3},{4\*1,4\*2,4\*3}};



&#x20;       System.out.println(arr\[1]\[1]);

&#x20;   }

}



output :



4



\-----------------------------------------------------------------------------------------



import java.util.Scanner;



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       int arr\[]\[]\[] = {

&#x20;           {

&#x20;               {1\*1, 1\*2, 1\*3},

&#x20;               {2\*1, 2\*2, 2\*3},

&#x20;               {3\*1, 3\*2, 3\*3}

&#x20;           },

&#x20;           {

&#x20;               {4\*1, 4\*2, 4\*3},

&#x20;               {5\*1, 5\*2, 5\*3},

&#x20;               {6\*1, 6\*2, 6\*3},

&#x20;               {7\*1, 7\*2, 7\*3},

&#x20;               {8\*1, 8\*2, 8\*3}

&#x20;           }

&#x20;       };

&#x20;       System.out.println(arr\[1]\[1]\[1]); // Prints 5\*2 -> 10

&#x20;   }

}



OUTPUT:

10



\----------------------------------------------------------------------------------------

AUTOBOXING



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       System.out.println("Auto boxing : ");



&#x20;       int i = 20;

&#x20;       Integer i1 = i; // Autoboxing

&#x20;       System.out.println(i1);



&#x20;       float f = 12.50f;

&#x20;       Float f1 = f;   // Autoboxing

&#x20;       System.out.println(f1);



&#x20;       char c = 'N';

&#x20;       Character c1 = c; // Autoboxing

&#x20;       System.out.println(c1);

&#x20;   }

}



OUTPUT:



Auto boxing :

20

12.5

N





=---------------------------------------------------------------------



unboxing:



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       System.out.println("Unboxing : ");



&#x20;       Integer i1 = 20;

&#x20;       int i = i1; // Unboxing

&#x20;       System.out.println(i);



&#x20;       Float f1 = 12.50f;

&#x20;       float f = f1; // Unboxing

&#x20;       System.out.println(f);



&#x20;       Character c1 = 'N';

&#x20;       char c = c1; // Unboxing

&#x20;       System.out.println(c);

&#x20;   }

}





OUTPUT:





Unboxing :

20

12.5

N





\-----------------------------------------------------------------------------------------------

constructor :

String Class – Constructors



1\. public java.lang.String();



2\. public java.lang.String(java.lang.String);



3\. public java.lang.String(char\[]);



4\. public java.lang.String(char\[], int, int);



5\. public java.lang.String(int\[], int, int);



6\. public java.lang.String(byte\[], int, int, int);



7\. public java.lang.String(byte\[], int);



8\. public java.lang.String(byte\[], int, int, java.lang.String);



9\. public java.lang.String(byte\[], int, int, java.nio.charset.Charset);



10\. public java.lang.String(byte\[], java.lang.String);



11\. public java.lang.String(byte\[], java.nio.charset.Charset);



12\. public java.lang.String(byte\[], int, int);



13\. public java.lang.String(byte\[]);



14\. public java.lang.String(java.lang.StringBuffer);



15\. public java.lang.String(java.lang.StringBuilder);



16\. java.lang.String(char\[], boolean);



&#x20; Integer Constructors

&#x20;

1\. public java.lang.Integer(int);



2\. public java.lang.Integer(java.lang.String) throws java.lang.NumberFormatException;



&#x09;charcter constructor :



1\. public java.lang.Character(char);



&#x09;float constructor :



1\. public java.lang.Float(float);



2\. public java.lang.Float(double);



3\. public java.lang.Float(int );



NARROWING:



FLOAT :



class Main

{

&#x20;   public static void main(String args\[]) // args is an array object

&#x20;   {

&#x20;       int i = 0;

&#x20;       long l = 0L;

&#x20;       float f = 0.0f;

&#x20;       double d = 0.0D;



&#x20;       System.out.println("Narrowing");

&#x20;       Float f1 = new Float("23.50"); // calling constructor

&#x20;       i = f1.intValue();

&#x20;       System.out.println(i);

&#x20;   }

}





output :



Narrowing

23



\------------------------------------------------------------------------------



STORE A DOUBLE STRING TYPE INTO A LONG :



class Main

{

&#x20;   public static void main(String args\[]) // args is an array object

&#x20;   {

&#x20;       int i = 0;

&#x20;       long l = 0L;

&#x20;       float f = 0.0f;

&#x20;       double d = 0.0D;

&#x20;       Double d1 = new Double("23.501235"); // calling constructor

&#x20;       l = d1.longValue();

&#x20;       System.out.println(l);

&#x20;   }

}



OUTPUT:



23



\-----------------------------------------------------------------------------------

WRapper class :



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       Integer i1 = new Integer(100);

&#x20;       Integer i2 = new Integer("100");



&#x20;       Float f1 = new Float(100.50f);

&#x20;       Float f2 = new Float("100.50");

&#x20;       Float f3 = new Float(100.50d);



&#x20;       Double d1 = new Double(100.50);

&#x20;       Double d2 = new Double("100.50d");



&#x20;       Character c1 = new Character('G');

&#x20;       Character c22 = new Character("NGP"); //returns error



&#x20;

&#x20;   }

}



OUTPUT :



Main.java:14: error: incompatible types: String cannot be converted to char

&#x20;       Character c22 = new Character("NGP");

&#x20;                                     ^





\------------------------------------------------------------------------------------

class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       Integer i1 = new Integer(100);

&#x20;       Integer i2 = new Integer("100");



&#x20;       Float f1 = new Float(100.50f);

&#x20;       Float f2 = new Float("100.50");

&#x20;       Float f3 = new Float(100.50d);



&#x20;       Double d1 = new Double(100.50);

&#x20;       Double d2 = new Double("100.50d");



&#x20;       Character c1 = new Character('N');

&#x20;

&#x20;       Character c22 = new Character('G');



&#x20;

&#x20;       System.out.println("Integers: " + i1 + ", " + i2);

&#x20;       System.out.println("Floats: " + f1 + ", " + f2 + ", " + f3);

&#x20;       System.out.println("Doubles: " + d1 + ", " + d2);

&#x20;       System.out.println("Characters: " + c1 + ", " + c22);

&#x20;   }

}



OUTPUT:



Main.java:3: warning: \[removal] Integer(int) in Integer has been deprecated and marked for removal

&#x20;       Integer i1 = new Integer(100);

&#x20;                    ^

Main.java:4: warning: \[removal] Integer(String) in Integer has been deprecated and marked for removal

&#x20;       Integer i2 = new Integer("100");

&#x20;                    ^

Main.java:6: warning: \[removal] Float(float) in Float has been deprecated and marked for removal

&#x20;       Float f1 = new Float(100.50f);

&#x20;                  ^

Main.java:7: warning: \[removal] Float(String) in Float has been deprecated and marked for removal

&#x20;       Float f2 = new Float("100.50");

&#x20;                  ^

Main.java:8: warning: \[removal] Float(double) in Float has been deprecated and marked for removal

&#x20;       Float f3 = new Float(100.50d);

&#x20;                  ^

Main.java:10: warning: \[removal] Double(double) in Double has been deprecated and marked for removal

&#x20;       Double d1 = new Double(100.50);

&#x20;                   ^

Main.java:11: warning: \[removal] Double(String) in Double has been deprecated and marked for removal

&#x20;       Double d2 = new Double("100.50d");

&#x20;                   ^

Main.java:13: warning: \[removal] Character(char) in Character has been deprecated and marked for removal

&#x20;       Character c1 = new Character('N');

&#x20;                      ^

Main.java:15: warning: \[removal] Character(char) in Character has been deprecated and marked for removal

&#x20;       Character c22 = new Character('G');

&#x20;                       ^

9 warnings

Integers: 100, 100

Floats: 100.5, 100.5, 100.5

Doubles: 100.5, 100.5

Characters: N, G



\------------------------------------------------------------------------------------------------------



You are given a large integer represented as an integer array digits, where each digits\[i] is the ith digit of the integer. The digits are ordered from most significant to least significant in left-to-right order. The large integer does not contain any leading 0's.



Increment the large integer by one and return the resulting array of digits.

Example 1:



Input: digits = \[1,2,3]



Output: \[1,2,4]



Explanation:



The array represents the integer 123. Incrementing by one gives 123 + 1 = 124. The last digit is less than 9, so only it changes.



class Solution {

&#x20;   public int\[] plusOne(int\[] digits) {



&#x20;       for (int i = digits.length - 1; i >= 0; i--) {



&#x20;           if (digits\[i] < 9) {

&#x20;               digits\[i]++;

&#x20;               return digits;

&#x20;           }



&#x20;           digits\[i] = 0;

&#x20;       }



&#x20;       int result\[] = new int\[digits.length + 1];

&#x20;       result\[0] = 1;



&#x20;       return result;

&#x20;   }

}



OUTPUT:



Input: digits = \[1,2,3]



Output: \[1,2,4]



\---------------------------------------------------------------------------------

Exception Handling:



Types of Errors:



1\. Compile



1\. Missing semicolon.

2\. Missing brackets in classes or methods.

3\. Missing double quotes in strings.

4\. Use of undeclared variables.

5\. Incompatible types in assignments/initialization.

6\. Bad reference to objects.

7\. Use of in place of ==operator.

8\. An attempt to access a nonexisting file (FileNotFoundException).



2\. Runtime



Sometimes a program may compile successfully creating the .clas file but may not run properly.

Such programs may produce wrong results due to wrong logic.

1\. Dividing by zero(ArithmeticException).

2\. Accessing an element that is out of bounds of an array (ArrayIndexOutOfBoundsException).

3\. Trying to store a value an array of an incompatible class or type(ArrayStoreException).

4\. Passing a parameter that is not a valid range or value for a method.

5\. Converting invalid string to a number.\*/



3\. Logical :



1.age>120

2.avg>100



\---------------------------------------------------------------------------------



EXCEPTION HANDLING :



import java.util.Scanner;

class Main {

&#x20;   public static void main(String\[] args) {

&#x20;

&#x20;   Scanner sc = new Scanner(System.in);

&#x20;   System.out.print("Enter No : ");

&#x20;   int a = sc.nextInt();



&#x20;   int c = a / 0; // Throws ArithmeticException at runtime

&#x20;   System.out.println("Ans : " + c);

&#x20;   System.out.println("Hello....");

&#x20;   }

}



OUTPUT :



Enter No : 3

ERROR!

Exception in thread "main" java.lang.ArithmeticException: / by zero

&#x09;at Main.main(Main.java:11)





\----------------------------------------------------------------------------------------------



program :



import java.util.Scanner;



public class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       Scanner sc = new Scanner(System.in);

&#x20;       System.out.print("Enter No : ");

&#x20;       int a = sc.nextInt();

&#x20;

&#x20;       try {

&#x20;           int c = a / 0;

&#x20;           System.out.println("Ans1 : " + c);

&#x20;       } catch (Exception ex) {

&#x20;           System.out.println(ex.getMessage()); // information

&#x20;           int c = a / 2; // solution

&#x20;           System.out.println("Ans2 : " + c);

&#x20;       }

&#x20;

&#x20;       System.out.println("Hello....");

&#x20;       sc.close();

&#x20;   }

}

//stored in java lang package

//exception pre defined



OUTPUT :



Enter No : 4

/ by zero

Ans2 : 2

Hello....



\------------------------------------------------------------------------------



class Main {

&#x20;   public static void main(String\[] args) {

&#x20;

&#x20;       int invalid = 0, valid = 0, num;

&#x20;       for (int i = 0; i < args.length; i++) {

&#x20;           try {

&#x20;               num = Integer.parseInt(args\[i]);

&#x20;               valid++;

&#x20;           } catch (Exception ex) {

&#x20;               invalid++;

&#x20;               continue;

&#x20;           }

&#x20;       }

&#x20;       System.out.println("Valid Numbers : " + valid);

&#x20;       System.out.println("Invalid Numbers : " + invalid);

&#x20;   }

}



OUTPUT :



Valid Numbers : 0

Invalid Numbers : 0



\---------------------------------------------------------------------------------

&#x20;1) **without finally block**





**class Main {**

&#x20;   **public static void main(String args\[]) {**

&#x20;       **try {**

&#x20;           **int a = 10;**

&#x20;           **int b = 0;**

&#x20;           **int c = a / b;**

&#x20;           **System.out.println("c is : " + c);**

&#x20;       **} catch (ArithmeticException ex) {**

&#x20;           **System.out.println("Divide by zeroooo error");**

&#x20;       **}**

&#x20;       **System.out.println("After Catch Block");**

&#x20;   **}**

**}**



**OUTPUT :**



**Divide by zeroooo error**

**After Catch Block**



**2)**

&#x20;

**WITH FINALLY BLOCK :**



**class Main**

**{**

**public static void main(String args\[])**

**{**

**try**

**{**

**int a=10;**

**int b=0;**

**int c=a/b;**

**System.out.println("c is : " + c);**

**}**

**catch(ArithmeticException ex)**

**{**

**System.out.println("Divide by zeroooo error");**

**}**

**finally**

**{**

**System.out.println("After Catch Block");**

**}**

**}**

&#x20;**}**



**output :**



**Divide by zeroooo error**

**After Catch Block**



\----------------------------------------------------------------------------------

1. **throw**

&#x09;													// **Example of user defined exception**



class NGPException extends Exception {

&#x20;   public NGPException(String msg) {

&#x20;       super(msg);+

&#x20;   }

}



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       try {

&#x20;           int age = 125;

&#x20;           if (age >= 120) {

&#x20;               throw new NGPException("Check over age");

&#x20;           } else {

&#x20;               System.out.println("Valid age: " + age);

&#x20;           }

&#x20;       } catch (NGPException e) {

&#x20;           System.out.println("Caught Exception: " + e.getMessage());

&#x20;       }

&#x20;   }

}



OUTPUT :



Caught Exception: Check over age



\--------------------------------------------------------------

class NGPException extends Exception {

&#x20;   public NGPException(String msg) {

&#x20;       super(msg);

&#x20;   }

}



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       try {

&#x20;           int age = 24;

&#x20;           if (age >= 120) {

&#x20;               throw new NGPException("Check vote age ...");

&#x20;           } else {

&#x20;               System.out.println("Valid Age");

&#x20;           }

&#x20;       } catch (NGPException ex) {

&#x20;           System.out.println(ex.getMessage());

&#x20;       }

&#x20;   }

}



OUITPUT :



Valid Age



\----------------------------------------------------------------



class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       char c='A';

&#x20;       System.out.println(c-'0');

&#x20;       c='a';

&#x20;       System.out.println(c-'0');

&#x20;       c=1;

&#x20;       System.out.println(c-'0');

&#x09;c='A';

&#x20;       System.out.println(c-'B');

&#x20;       c='a';

&#x20;       System.out.println(c-'c');

&#x20;   }

}



OUTPUT :

17

49

\-47

\-1

\-2



\-----------------------------------------------------------------------------------------------



RULES OF FINALLY



If method returns a value and also has try, catch and finally blocks in it, then following two rules need to follow.

1\) If finally block returns a value then try and catch blocks may or may not return a value.



2\) If finally block does not return a value then both try and catch blocks must return a value.



\-> If try-catch-finally blocks are returning a value according to above rules, then you should not keep any statements after finally block. Because they become unreachable and in Java.



\-> finally block overrides any return values from try and catch blocks.



\-------------------------------------------------------------------------------------------------



Question:



Given two non-negative integers num1 and num2 represented as strings, return the sum of num1 and num2, also represented as a string.



You must not convert the input strings directly into integers.



Example 1:

Input: num1 = "11", num2 = "123"

Output: "134"





Example 2:

Input: num1 = "456", num2 = "77"

Output: "533"





Example 3:

Input: num1 = "0", num2 = "0"

Output: "0"





ANSWER :



class Solution {

&#x20;   public String addStrings(String num1, String num2) {

&#x20;       int i = num1.length() - 1;

&#x20;       int j = num2.length() - 1;

&#x20;       int carry = 0;

&#x20;       StringBuilder result = new StringBuilder();



&#x20;       while (i >= 0 || j >= 0 || carry != 0) {

&#x20;           int d1 = (i >= 0) ? num1.charAt(i) - '0' : 0;

&#x20;           int d2 = (j >= 0) ? num2.charAt(j) - '0' : 0;



&#x20;           int total = d1 + d2 + carry;

&#x20;           result.append(total % 10);

&#x20;           carry = total / 10;



&#x20;           i--;

&#x20;           j--;

&#x20;       }



&#x20;       return result.reverse().toString();

&#x20;   }

}

\------------------------------------------------------------------------------------------------------------------------



67\. Add Binary

Medium

Topics

premium lock icon

Companies

Given two binary strings a and b, return their sum as a binary string.



&#x20;



Example 1:



Input: a = "11", b = "1"

Output: "100"

Example 2:



Input: a = "1010", b = "1011"

Output: "10101"

&#x20;



Constraints:



1 <= a.length, b.length <= 104

a and b consist only of '0' or '1' characters.

Each string does not contain leading zeros except for the zero itself.



ANSWER :



class Solution {

&#x20;   public String addBinary(String a, String b) {

&#x20;       StringBuilder sb = new StringBuilder();

&#x20;       int i = a.length() - 1, j = b.length() - 1, carry = 0;



&#x20;       while (i >= 0 || j >= 0 || carry == 1) {

&#x20;           int sum = carry;

&#x20;           if (i >= 0) sum += a.charAt(i--) - '0';

&#x20;           if (j >= 0) sum += b.charAt(j--) - '0';

&#x20;           sb.append(sum % 2);

&#x20;           carry = sum / 2;

&#x20;       }



&#x20;       return sb.reverse().toString();

&#x20;   }

}

