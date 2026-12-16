## &#x09;STREAMS



>Streams introduced at java version 8.

> Its used to process data from arrays and collection

>helps to write code simple and readable

> It supports filtering, sorting and transforming data

>A stream can be process only once

>It doesn't modify original data.



\---------------------------------------------------------------------------



EXAMPLE:



import java.util.Arrays;



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       int arr\[] = {10, 20, 30, 40, 50};

&#x20;       Arrays.stream(arr).forEach(System.out::println);

&#x20;   }

}



//:: - scope resolution operator. Always it used before method name.





OUTPUT :



10

20

30

40

50



\--------------------------------------------------------------------------------------

GENERATE NUMBERS DYNAMICALLY



// Generate numbers dynamically



import java.util.Arrays;

import java.util.stream.IntStream; // java.util.stream - package, IntStream - predefined interface



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       int\[] arr = IntStream.range(1, 50).toArray();

&#x20;       System.out.println(Arrays.toString(arr));

&#x20;   }

}



OUTPUT :



\[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34,

&#x20;35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49]



\------------------------------------------------------------------------------------------------



TO FIND EVEN NUMBERS IN STREAM



import java.util.Arrays;

import java.util.stream.IntStream; // java, util, stream - paclages , IntStream - predefined class



class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       int arr\[]=IntStream.range(1,50).toArray();

&#x20;       int res\[]=Arrays.stream(arr).filter(n->n%2==0).toArray();

&#x20;       System.out.println(Arrays.toString(res));



&#x20;

&#x20;   }

}



OUTPUT:

\[2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 32, 34, 36, 38, 40, 42, 44, 46, 48]

\----------------------------------------------

&#x20;    TO FING ODD NUMBERS IN STREAM



import java.util.Arrays;

import java.util.stream.IntStream; // java, util, stream - paclages , IntStream - predefined class



class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       int arr\[]=IntStream.range(1,50).toArray();

&#x20;       int res\[]=Arrays.stream(arr).filter(n->n%2==0).toArray();

&#x20;       System.out.println(Arrays.toString(res));



&#x20;       // For Odd Number

&#x20;       Arrays.stream(arr).filter(n->n%2!=0).forEach(System.out::println);

&#x20;   }

}

OUTPUT:

\[2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 32, 34, 36, 38, 40, 42, 44, 46, 48]

1

3

5

7

9

11

13

15

17

19

21

23

25

27

29

31

33

35

37

39

41

43

45

47

49



\--------------------------------------------------------------

SUM IN STREAM

import java.util.Arrays;

import java.util.stream.IntStream;



class Main

{

public static void main(String args\[])

{

System.out.println("Sum is : " + Arrays.stream(IntStream.range(1,10).toArray()).sum());

}



OUTPUT:

Sum is : 45



\------------------------------------------------------------

STREAM(SUM AND MAX)



class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       System.out.println("Sum is : " + Arrays.stream(IntStream.range(1,10).toArray()).sum());

&#x20;       System.out.println("Max is : " + Arrays.stream(IntStream.range(1,50).toArray()).max().getAsInt());

&#x20;   }

}



OUTPUT:

Sum is : 45

Max is : 49

\--------------------------------------------------

Write a Java program to calculate and print the square of each element in an array using Java Streams.



(MAP)



import java.util.Arrays;

import java.util.stream.IntStream; // java, util, stream - packages, IntStream - predefined class



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       int\[] arr = {2, 3, 4, 5, 6};

&#x20;       Arrays.stream(arr).map(n -> n \* n).forEach(System.out::println);

&#x20;   }

}

// map used to transform each element into a new value



output:





4

9

16

25

36





\----------------------------------------------------------------------------------------------



**PRINT IN SINGLE LINE:(FILTER)**



import java.util.Arrays;

import java.util.stream.IntStream; // java, util, stream - packages, IntStream - predefined class



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       int\[] arr = {2, 3, 4, 5, 6};

&#x20;       Arrays.stream(arr).filter(n -> n >=n).forEach(e->System.out.print(e+" "));

&#x20;   }

}

// map used to transform each element into a new value



OUTPUT:



2 3 4 5 6



\-------------------------------------------------------------------------------------------------

ABSOLUTE VALUE :



import java.util.Arrays;

import java.util.stream.IntStream; // java, util, stream - packages, IntStream - predefined class



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       int\[] arr = {2, 3, 4, 5, 6};



&#x20;       Arrays.stream(arr)

&#x20;             .map(n -> Math.abs(n))

&#x20;             .forEach(e -> System.out.print(e + " "));

&#x20;   }

}



OUTPUT:



2 3 4 5 6



\-------------------------------------------------------------------------------------------------

DISTINCT VALUE :



// Distinct values using Java Stream API



import java.util.Arrays;



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       int\[] arr = {2, 3, 2, 4, 5, 4, 6};



&#x20;       Arrays.stream(arr)

&#x20;             .map(n -> Math.abs(n))

&#x20;             .distinct()

&#x20;             .forEach(e -> System.out.print(e + " "));

&#x20;   }

}



OUTPUT :



2 3 4 5 6



\-----------------------------------------------------------------------------------------------



import java.util.Arrays;



class Solution {

&#x20;   public int thirdMax(int\[] nums) {

&#x20;       int\[] res = Arrays.stream(nums).distinct().sorted().toArray();

&#x20;       System.out.println("Length : " + res.length);



&#x20;       if (res.length < 3) {

&#x20;           return res\[res.length - 1];

&#x20;       }

&#x20;       return res\[res.length - 3];

&#x20;   }

}



class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       int nums\[] = {1, 1, 1, 2, 2, 3, 4, 5, 6, 7, 4, 5};

&#x20;       Solution s = new Solution();



&#x20;       int res = s.thirdMax(nums);

&#x20;       System.out.println("Third Max : " + res);

&#x20;   }

}





output:

Length : 7

Third Max : 5

\--------------------------------------------------------------------------------------------------

Java Modules

1\. J2SE - java to standard edition - Core java -  desktop application

Core java

2\. j2ee java to enterprise edition - web application

&#x09;1. WCD - web component development

&#x09;	1. servlet - 2. jsp (java server page)

&#x09;2. BCD - Business component development

&#x09;	1 EJB (Enterprise java bean)

&#x09;Alternate

&#x09;	Spring

&#x09;	1. spring core, 2. Spring MVC 3. Spring Boot

3\. j2me - Java to Micro edition - mobile applications



\------------------------------------------------------------------------

# &#x20;              oops



Object oriented programming System or Structure

1\. class

2\. object

3\. encapsulation

4\. abstraction

5\. polymorphism

6\. inheritance

7\. dynamic binding

8\. message passing



\---------------------------------------------------------------------------------

class - user defined datatype

object - blueprint of class

&#x09;n no object can create



\----------------------------------------------------------------------------------



example :





class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       Emp e = new Emp(); // new operator keyword creates object

&#x20;       e.display();

&#x20;   }

}

class Emp // Emp - name of class

{

&#x20;   void display()

&#x20;   {

&#x20;       System.out.println("From method");

&#x20;   }

}





output :



From method



\-----------------------------------------------------------------------



PRINT EMPLOYEE DETAILS :



class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       Emp e1 = new Emp();

&#x20;       e1.input(101, 50000, "sree");

&#x20;       e1.display();

&#x20;   }

}

class Emp // Emp - name of class

{

&#x20;   int eno, sal; // instance variable

&#x20;   String ename; // instance variable



&#x20;   void input(int e, int s, String na)

&#x20;   {

&#x20;       eno = e;

&#x20;       sal = s;

&#x20;       ename = na;

&#x20;   }



&#x20;   void display()

&#x20;   {

&#x20;       System.out.println("Emp No : " + eno);

&#x20;       System.out.println("Emp Sal : " + sal);

&#x20;       System.out.println("Emp Name : " + ename);

&#x20;   }

}



OUTPUT :



Emp No : 101

Emp Sal : 50000

Emp Name : sree





\-------------------------------------------------------------------------------------



import java.util.Scanner;



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       System.out.print("Enter No : ");

&#x20;       int no = sc.nextInt();

&#x20;       sc.nextLine(); // Clears the leftover newline character



&#x20;       Emp e\[] = new Emp\[no]; // Creates the array of references



&#x20;       for (int i = 0; i < no; i++) {

&#x20;           e\[i] = new Emp(); // Instantiates each individual object



&#x20;           System.out.print("Enter Emp No : ");

&#x20;           int eno = sc.nextInt();

&#x20;

&#x20;           System.out.print("Enter Salary : ");

&#x20;           double s = sc.nextDouble();

&#x20;           sc.nextLine(); // Clears the buffer before reading a String



&#x20;           System.out.print("Enter Name : ");

&#x20;           String na = sc.nextLine();



&#x20;           e\[i].input(eno, s, na);

&#x20;           e\[i].display();

&#x20;       }

&#x20;

&#x20;       sc.close();

&#x20;   }

}



class Emp // Emp - name of class

{

&#x20;   int eno; // instance variable

&#x20;   double sal; // changed to double to match main

&#x20;   String ename; // instance variable



&#x20;   void input(int e, double s, String na) // changed s to double

&#x20;   {

&#x20;       eno = e;

&#x20;       sal = s;

&#x20;       ename = na;

&#x20;   }



&#x20;   void display()

&#x20;   {

&#x20;       System.out.println("Emp No : " + eno);

&#x20;       System.out.println("Emp Sal : " + sal);

&#x20;       System.out.println("Emp Name : " + ename);

&#x20;   }

}



OUTPUT :



Enter No : 3

Enter Emp No : 101

Enter Salary : 90000

Enter Name : SREE

Emp No : 101

Emp Sal : 90000.0

Emp Name : SREE

Enter Emp No : 102

Enter Salary : 800000

Enter Name : DHARA

Emp No : 102

Emp Sal : 800000.0

Emp Name : DHARA

Enter Emp No : 103

Enter Salary : 50000

Enter Name : YASH

Emp No : 103

Emp Sal : 50000.0

Emp Name : YASH



\---------------------------------------------------------------------------------------



import java.util.Scanner;

class Main

{

public static void main(String args\[])

{

Scanner sc=new Scanner(System.in);

Emp e=new Emp();

System.out.print("Enter Name :");

String na=sc.nextLine();

System.out.print("Enter Regno :");

int r=sc.nextInt();

System.out.print("Enter Salary :");

int s=sc.nextInt();

sc.nextLine();

System.out.print("Enter dept :");

String dept=sc.nextLine();

e.input(r,s,na,dept);

e.display();

&#x20;

}}

class Emp // Emp - name of class

{

int eno,sal; // instance variable

String ename,edept; // instance variable

void input(int eno,int sal,String ename,String edept)

{

this.eno=eno; // this refers current object

this.sal=sal;

this.ename=ename;

this.edept=edept;

}

void display()

{

System.out.println("Emp No : " + eno);

System.out.println("Emp Sal : " + sal);

System.out.println("Emp Name : " + ename);

System.out.println("Emp dept : " + edept);

}

}



OUTPUT :



Enter Name :sree

Enter Regno :138

Enter Salary :450000

Enter dept :csbs

Emp No : 138

Emp Sal : 450000

Emp Name : sree

Emp dept : csbs



\-------------------------------------------------------------------------------------------------------

String is immutable - can't change value

StringBuffer, StringBuilder - can change like insert, remove, append

// String is immutable in java

\-------------------------------------------------------------------------------------------------

class Main

{ public static void main(String args\[])

{

String s="NGP";

System.out.println(s); // NGP

s.concat("Coimbatore"); // doesn't allow to change

System.out.println(s);

}}



OUTPUT:

NGP

NGP



\-----------------------------------------------------------------------------------------

