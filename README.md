//# Assignment2Question1.java
import java.util.*;

class Bin1{
public static void main(String a[]){
Scanner s=new Scanner(System.in);

System.out.println("Enter num:");
int n=s.nextInt();

String b="";

while(n>0)
{
int r=n%2;
b=r+b;   //adding at front
n=n/2;
}

System.out.println("Binary="+b);

}
}
