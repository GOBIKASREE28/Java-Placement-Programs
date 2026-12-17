Object instantiation, Heap vs Stack references, Instance vs Local variables, Garbage Collection basics.

Default vs Parameterized constructors, Constructor chaining (this()), Instance \& Static initializer blocks

\------------------------------------------------------------------------------------------------------

import java.util.\*;



class Main {

&#x20;   public static void main(String\[] args) {



&#x20;       LinkedHashSet<String> names = new LinkedHashSet<>();



&#x20;       names.add("Arun");

&#x20;       names.add("Bala");

&#x20;       names.add("Charan");

&#x20;       names.add("Arun"); // Duplicate

&#x20;       names.add("David");



&#x20;       System.out.println(names);

&#x20;       for(String s : names)

&#x20;           System.out.print(s + " ");

&#x20;   }

}



OUTPUT :



\[Arun, Bala, Charan, David]

Arun Bala Charan David

\-----------------------------------------------

### &#x09;operator instantiation



&#x20;example:



class Main

{

&#x20;   public static void main(String args\[])

&#x20;   {

&#x20;       Emp e = new Emp(); // e - reference variable

&#x20;       System.out.println(e);



&#x20;       Emp e1 = new Emp(); // Added 'Emp' type declaration

&#x20;       System.out.println(e1);

&#x20;   }

}

class Emp

{



}



output:



Emp@2bea5ab4

Emp@3d8314f0

\----------------------------------------------------------------------------------

&#x20;



###### FEATURE		   STACK MEMORY	        	HEAP MEMORY



STORES			Local variables,		Objects, instance variables

&#x09;		method calls



ACCESS			Only current thread		Shared among all threads



SPEED			Fast				Slower



SIZE			Smaller				Larger



LIFE			Ends when method ends		Exists until GC removes it

\------------------------------------------------------------------------------------------

&#x20;class Emp {

&#x20;   int empno = 1001;

&#x20;   String ename = "XYZ";

}



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       Emp e = new Emp();

&#x20;       System.out.println(e);

&#x20;       System.out.println(e.empno);

&#x20;       System.out.println(e.ename);

&#x20;       System.out.println(e);

&#x20;       System.out.println(new Emp().empno);

&#x20;       System.out.println(new Emp().ename);

&#x20;       System.out.println(new Emp());

&#x20;       System.out.println(new Emp());

&#x20;   }

}

output:

Emp@2a139a55

1001

XYZ

Emp@2a139a55

1001

XYZ

Emp@15db9742

Emp@6d06d69c

&#x20;

\-------------------------------------------------------------------------------

#### &#x09;constructor



class Emp {

&#x20;   int empno;//instance variable

&#x20;   String ename;//instance variable

&#x20;   public Emp() {//default constructor

&#x20;       System.out.println("From Default constructor");

&#x20;   }



&#x20;   // Parameterized constructor

&#x20;   public Emp(int empno, String ename)//parameterized constructor

&#x20;   {

&#x20;       this.empno = empno;

&#x20;       this.ename = ename;

&#x20;   }

}



class Main {

&#x20;   public static void main(String args\[]) {

&#x20;       Emp e1 = new Emp();

&#x20;       Emp e2 = new Emp(101, "Alice");

&#x20;       System.out.println(e2.empno + " " + e2.ename);

&#x20;   }

}

output:



From Default constructor

101 Alice

\------------------------------------------------------------------------------------

&#x20;In c lang - auto, static, extern, register

&#x20;> storage classes based on memory.

&#x20;> can use to any datatype

\---------------------------------------------------------------------------

&#x20;      static

> java supports only static

> we can use static before a variable, a method, a class and before a block

> static allows to retain a value or method throughout the program.



\--------------------------------------------------------------------------------



class Main {

&#x20;   static int i = 100;



&#x20;   static void meth() { // user static method

&#x20;       System.out.println("i is : " + i);

&#x20;   }



&#x20;   static {

&#x20;       System.out.println("Static block");

&#x20;   }



&#x20;   public static void main(String args\[]) { // predefined static method

&#x20;       meth();

&#x20;   }

}

output:

&#x20;

Static block

i is : 100

\------------------------------------------------------------------------------

Why do we use static in the main method?



Java program execute aagumbothu, JVM main method ah call pannum. Main method ah call panna JVM ku object create panna thevai irukka koodathu. So static use pannrom.

\-------------------------------------------------------------------------------



class Main {

&#x20;

&#x20;   public static void main(String args\[]) { // predefined static method

&#x20;      int i=100;

&#x20;       System.out.println("default i is : " + i);

&#x20;   }



}



output:

default i is : 100

\---------------------------------------------------------

&#x20; for int:

class Main {

&#x20;   static int i;



&#x20;   public static void main(String args\[]) { // predefined static int i=100;

&#x20;       System.out.println("default i is : " + i);

&#x20;   }



}



output:

default i is : 0

\------------------------------------------------------------

class Main {

&#x20;   static char i;



&#x20;   public static void main(String args\[]) { // predefined static int i=100;

&#x20;       System.out.println("default i is : " + i);

&#x20;   }



}



output:

default i is :

\------------------------------------------------------------

for float:



class Main {

&#x20;   static float i;



&#x20;   public static void main(String args\[]) { // predefined static int i=100;

&#x20;       System.out.println("default i is : " + i);

&#x20;   }



}



output:

default i is :0.0



\-------------------------------------------------------------------

class Emp {

&#x20;   String ename;

&#x20;   int eno;



&#x20;   public Emp() {

&#x20;       this(1001, "ABC");

&#x20;       System.out.println("From default constructor");

&#x20;   }



&#x20;   public Emp(int eno, String ename) {

&#x20;       this(200000);

&#x20;       this.eno = eno;

&#x20;       this.ename = ename;

&#x20;   }



&#x20;   public Emp(int sal) {

&#x20;       System.out.println("Emp No : " + eno);

&#x20;       System.out.println("Emp Name : " + ename);

&#x20;       System.out.println("Sal : " + sal);

&#x20;   }

}



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Emp e = new Emp();

&#x20;   }

}

output:



Emp No : 0

Emp Name : null

Sal : 200000

From default constructor



\---------------------------------------------------------------------------

constructor :import java.util.\*;



class ATM {

&#x20;   static int p;

&#x20;   static ATM d;

&#x20;   static int n, P = 0;



&#x20;   public ATM() {

&#x20;       System.out.print("Welcome Ur Name .... ");

&#x20;   }



&#x20;   public ATM(int p) {

&#x20;       ATM.p = p;

&#x20;   }



&#x20;   public ATM(int Amt, char T) {

&#x20;       if (T == 'W') {

&#x20;           if (Amt > ATM.p) {

&#x20;               System.out.println("Insufficient Balance!");

&#x20;           } else {

&#x20;               ATM.p = ATM.p - Amt;

&#x20;               System.out.println("You have Withdrawn : " + Amt + " Rs/-");

&#x20;           }

&#x20;       } else if (T == 'D') {

&#x20;           ATM.p = ATM.p + Amt;

&#x20;           System.out.println("You have Deposited: " + Amt + " Rs/-");

&#x20;       }

&#x20;   }



&#x20;   public ATM(char T) {

&#x20;       System.out.println("Balance Amount is : " + ATM.p);

&#x20;   }



&#x20;   static void options(Scanner sc) {

&#x20;       while (true) {

&#x20;           System.out.println("\\n\\t Select One Option : \\n\\t 1. Deposit \\n\\t 2. Withdraw  \\n\\t 3. Balance \\n\\t 4. Quit");

&#x20;           n = sc.nextInt();



&#x20;           if (n == 1) {

&#x20;               System.out.print("\\nEnter Amount to Deposit  :  ");

&#x20;               P = sc.nextInt();

&#x20;               d = new ATM(P, 'D');

&#x20;           } else if (n == 2) {

&#x20;               System.out.print("\\nEnter Amount to Withdraw : ");

&#x20;               P = sc.nextInt();

&#x20;               d = new ATM(P, 'W');

&#x20;           } else if (n == 3) {

&#x20;               d = new ATM('B');

&#x20;           } else if (n == 4) {

&#x20;               System.out.println("Thank you!");

&#x20;               break;

&#x20;           } else {

&#x20;               System.out.println("Invalid option. Try again.");

&#x20;           }

&#x20;       }

&#x20;   }



&#x20;   public static void main(String\[] args) {

&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       d = new ATM();



&#x20;       System.out.print("\\nEnter Principle Amount  : ");

&#x20;       P = sc.nextInt();

&#x20;       d = new ATM(P);



&#x20;       options(sc);

&#x20;       sc.close();

&#x20;   }

}

&#x20;

output:



Welcome Ur Name ....

Enter Principle Amount  : 678090



&#x09; Select One Option :

&#x09; 1. Deposit

&#x09; 2. Withdraw

&#x09; 3. Balance

&#x09; 4. Quit

2



Enter Amount to Withdraw : 3456

You have Withdrawn : 3456 Rs/-



&#x09; Select One Option :

&#x09; 1. Deposit

&#x09; 2. Withdraw

&#x09; 3. Balance

&#x09; 4. Quit

3

Balance Amount is : 674634



&#x09; Select One Option :

&#x09; 1. Deposit

&#x09; 2. Withdraw

&#x09; 3. Balance

&#x09; 4. Quit

1



Enter Amount to Deposit  :  23456

You have Deposited: 23456 Rs/-



&#x09; Select One Option :

&#x09; 1. Deposit

&#x09; 2. Withdraw

&#x09; 3. Balance

&#x09; 4. Quit

3

Balance Amount is : 698090



&#x09; Select One Option :

&#x09; 1. Deposit

&#x09; 2. Withdraw

&#x09; 3. Balance

&#x09; 4. Quit

4

Thank you!

\---------------------------------------------------------------------------------

class Emp {

&#x20;   String ename;

&#x20;   int sal;



&#x20;   // Two-parameter constructor

&#x20;   public Emp(String ename, int sal) {

&#x20;       this.ename = ename;

&#x20;       this.sal = sal;

&#x20;   }



&#x20;   // Copy constructor (object as parameter)

&#x20;   public Emp(Emp obj) {

&#x20;       ename = "Mr. " + obj.ename;

&#x20;       sal = obj.sal + 5000;

&#x20;   }



&#x20;   void showData() {

&#x20;       System.out.println("Emp Name :" + ename);

&#x20;       System.out.println("Salary :" + sal);

&#x20;   }

}



public class Main {

&#x20;   public static void main(String\[] args) {

&#x20;       Emp e1 = new Emp("ABC", 150000);

&#x20;       e1.showData();



&#x20;       Emp e2 = new Emp(e1);

&#x20;       e2.showData();

&#x20;   }

}

output:



Emp Name :ABC

Salary :150000

Emp Name :Mr. ABC

Salary :155000

\--------------------------------------------------------------------------------------

