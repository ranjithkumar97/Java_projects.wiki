Welcome to the Java_projects wiki!
package Scripting;
import java.util.*;

public class Scripting {
	static int c;
	static int d;
	static int e;
	String a;
	static String b;
	private static Scanner sc;
public static void main(String args[]){
sc = new Scanner(System.in);
System.out.println("enter the values to append");
String a=sc.nextLine(); //By using a scanner function to get (String_values) from the user
b=sc.nextLine();
c=sc.nextInt();
d=sc.nextInt();
e=c+d;
System.out.println(e);
System.out.println(a +" "+b);;
System.out.println(b);
}
}