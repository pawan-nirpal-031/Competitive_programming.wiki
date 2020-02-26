                                     **#  Palindrome Checking in Java**

Java String class does not have a reverse method as Strings are immutable But StringBuilder does so Create a StringBuilder object with a given string and reverse it then convert that StringBuilder object to String.

`
    Scanner sc=new Scanner(System.in);
    String s=sc.next();
    System.out.println( s.equals(new StringBuilder(s).reverse().toString())?"Yes":"No" );

`