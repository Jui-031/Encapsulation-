# Encapsulation-
I make a encapsulation banking system using java.
public class Account
{
    private String accountHolder;
    private double balance;

    public String getAccountHolder()
    {
        return accountHolder;
    }

    public void setAccountHolder(String accountHolder)
    {
        this.accountHolder = accountHolder;
    }

    public double getBalance()
    {
        return balance;
    }

    public void deposit(double amount)
    {
        if (amount > 0)
        {
            balance += amount;
            System.out.println("You have deposited: " + amount + " Rs.");
            System.out.println("New balance: " + balance + " Rs.");
        }
        else
        {
            System.out.println("Invalid deposit amount");
        }
    }

    public void withdraw(double amount)
    {
        if (amount > 0 && amount <= balance)
        {
            balance -= amount;
            System.out.println("You have withdrawn: " + amount + " Rs.");
            System.out.println("New balance: " + balance + " Rs.");
        }
        else
        {
            System.out.println("Invalid or insufficient balance for withdrawal");
        }
    }

    // ✅ main method inside the SAME class → no more errors
    public static void main(String[] args)
    {
        Account account = new Account();

        account.setAccountHolder("Deepak");

        account.deposit(10000);
        account.withdraw(3000);

        account.deposit(-20000);
        account.withdraw(100000);
    }
}
