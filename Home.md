# Welcome to the pohbot wiki!

## Introduction
phobot is a bot that allows you to tip and make payments to any a user with your favorite Solana block chain cryptocurrency. Integration in dev for Discord and then extending to twitch, youtube chat or even ability to embed in a website. pohbot is free to use. The only fees are the withdrawl network fees, required by every cryptocurrency, and deposit

## Features:

* **$tip:** tip to another user
* **$bal:** show balance of current tokens
* **$deposit:** deposit funds from external source
* **$withdraw**: withdraw tokens from account(in dev)
* **$currencies:** list of tokens supported
* **$help:** show what the bot does and show list of commands

### Tip
When you want to tip users. You will need to have enough correct amount in your balance to use tip.

**Command Format:**

$tip TokenAmount TokenSymbol @user1 @user2 @userN

### Balance
Check you balance in your account.

**Command Format:**

$bal TokenSymbol

$bals 

(for all the tokens in the pohbot)

### Deposit
Deposit Solana(SOL) funds to the pohbot account using solana wallet.

**Command Format:**

$deposit TokenAmount TokenSymbol WalletAddress

### Withdraw**
Take Withdrawal from your pohbot account to appropriate wallet.

**Command Format:**

$withdraw TokenAmount TokenSymbol WalletAddress

### Supported Tokens
To list all the Tokens supported currently.

**Command Format:**

$currencies

### Help
This will list all the information on pohbot and to list command format help.

**Command Format:**

$help

