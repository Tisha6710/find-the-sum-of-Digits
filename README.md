# find-the-sum-of-Digits
package Recursion;
import java.util.Scanner;
public class sumOfDigits {
    static int sum(int n){
        if(n<10){
            return n;

        }
        int last=n%10;
        int remain=n/10;

        return last + sum(remain);
    }

    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();
        System.out.println(sum(n));
    }

}
