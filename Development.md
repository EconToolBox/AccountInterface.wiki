# Accounts

A account is a point of reference for payment. This could be the classtype itself or a wrapper for the object. 

## Types

### Player Account

The player account is a wrapper that references a OfflinePlayer. 

#### Getting a Player Account

```java
OfflinePlayer player;
PlayerAccount<?> account = AccountInterface.getGlobal().getPlayerAccount(player);
```

### Player Bank Account

The player may have bank accounts attached to the profile. This can be used to separate the players money

```java
PlayerAccount<?> account;
Collection<BankAccount<?>> bankAccounts = account.getBanks();
```

# Payment

## Creating a payment

```java
Account from; //optional
Currency currency; //optional
String reason; //optional
double amount; //required 
Plugin plugin; //required


Payment payment = new PaymentBuilder()
    .setFrom(from)
    .setAmount(amount)
    .setCurrency(currency)
    .setReason(reason)
    .build(plugin);
```

## Deploying a payment

Payments can be asynced, this is why it returns a ``CompletableFuture``

```java
Account<?> account;
Payment payment;
CompletableFuture<Transaction> result = account.withdraw(payment);
completableFuture<Transaction> result2 = account.deposit(payment);
```

