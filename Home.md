

********NEEDED******** 
- Vault
- Essentials​

![](https://proxy.spigotmc.org/c39ffb593f8b1a30d8e0951785f5b482d208c786?url=http%3A%2F%2Fi.imgur.com%2F8vYYuai.gif)Current Commands:
/CreditCard loan <username> <needed amount> <four pin code> =This is for the player to loan money.

/CreditCard owe <username> = This command allows the player to see how much money he/she owes.

/CreditCard pay <username> <needed amount>=This command allows the player to pay their debt, specific amount

/CreditCard pay <username> all =This command allows the player to pay their whole debt

/CreditCard register <username> <password> =This command allows the player to register in order to be loan money

/CreditCard forgot <username> <password> = This command allows the player to get their forgotten pin via password

/CreditCard gui <username> <four pin code>= This command opens up the GUI menu for players to use

/CreditCard rewards = Lists the rewards

/CreditCard rewards <reward name> <four pin code>= Gives the reward base on the reward name given


/CreditCard auto<rauto pay amount> <four pin code>= Allows player to pay an amount automatically ever hour

![](https://proxy.spigotmc.org/058bf9c3ed03b9a477f785df15b047557c0eaf7b?url=http%3A%2F%2Fi.imgur.com%2F32LMZdl.gif)
Allows users to be loan money and to pay it back. And is totally protected from other players trying to steal their money that they could be loaned.
Players pay auto amounts to the debt they owe
Players recieve points for taking loans to spend on rewards.
![](https://proxy.spigotmc.org/297c691e06cfb572478bc1f88cc41928fb47713e?url=http%3A%2F%2Fi.imgur.com%2FA2BNZiF.gif)
The Current Permissions(everything is on OP by default)
    creditcard.use.pay - Permission to pay back the amount you owe.
    
    creditcard.use.owe - Permission to see the amount you owe.
    
    creditcard.use.forgot- Permission to retrive your pin number
    
    creditcard.use.loan - Permission to take out a loan.
    
    creditcard.use.reg - Permission to register for a credit-card.
    
    creditcard.use.auto- Permission to auto pay loan
    
    creditcard.use.loan.rankone - Permission to owe $1000 or less debt.
    
    creditcard.use.loan.ranktwo - Permission to owe $2000 or less debt.
    
    creditcard.use.loan.rankthree - Permission to owe $3000 or less debt.
    
    creditcard.use.loan.rankfour - Permission to owe $4000 or less debt.
    
    creditcard.use.loan.rankfive - Permission to owe $5000 or less debt.
    
    creditcard.use.loan.ranksix - Permission to owe $6000 or less debt.
    
    creditcard.use.gui - Permission to use the GUI inventory to take loans and others that will be soon added
    
    creditcard.use.loan.defaultamount - Permission to have $500 or less debt.
    
    creditcard.use.basic - Includes all dark green permissions.


![](https://proxy.spigotmc.org/206a68a58929ffba78ccffbcbf9b36fa82539612?url=http%3A%2F%2Fi.imgur.com%2FqOssdAF.gif)
✔Having interest, and due dates to be paid by.

✔Also, alert a player if they were to be a victim of a hack ( in this plugin) though it is impossible.

✔And to have custom limits

✔Ranks

✔Point and reward system

Adding reset debt by staff

Add features to custom msg system
​

**PlayerData yml file:**

default (no player data):
    cardinfo:

**With player data(outline):**

    cardinfo:
    UUID NUMBER
        pin:
        username:
        password:
        debt:
        time:
        maxPointsToday:
        points:
 

**Example of the file with Player Data:**


    cardinfo:
      9629ee9f-770d-4606-a89c-6755a498ccbd:
        pin: 1086
        username: dogboy602k
        password: '123'
        debt: 246.0
        time: 1501704905
        maxPointsToday: 2.46
        points: 2.46
        auto: 0.0

**Example of the Config file :**

    # Here you can confiqure various setting for players to obide by
    # you can look at my tutorial if you need help
    # https://www.youtube.com/watch?v=p0b-JIqrCtE
    # https://www.youtube.com/watch?v=vUeSsbtX4E0&t=3s

    debtdeadline: 30
    hackerdetect: true
    intrestrate: .0375
    perdays: 7
    rankone: 1000
    ranktwo: 2000
    rankthree: 3000
    rankfour: 4000
    rankfive: 5000
    ranksix: 6000
    defaultamount: 500
    buttonadd1: 100
    buttonadd2: 1000
    buttonsubtract1: 100
    buttonsubtract2: 1000
    pointsrecived: 10
    pointsper: 1000
    maxpoints: 1000
    punishcommand: kill %player%

    # =====================[Custom messages]=====================
    # You can adjust the messages that are sent to players to your
    # liking and into any language, please do note for some
    # use these variables to help you
    # use %player% for player name
    # use %debt% for player debt amount
    # use %point% for player point amount
    # use %pointcost% for reward cost point amount
    # use %reward% for reward name
    # use %rewarddes% for reward description
    # use %bal% for balance
    # use %auto% for player auto pay amount
    # use %payamount% for player pay amount
    # use %maxloanable% for player max loanable amount
    # use %loanamount% for player requested loan amount
    # use %timeover% for days over the due deadline
    # use %daysLeft% for days left till the due deadline
    # use %timeover% for days over the due deadline
    
    #==============[IMPORTANT]==============
    # Since the custom msg system is new please do NOT add new
    # or remove variables from the msg, only replace the non
    # variables, if you do not there may be errors.
    # EXAMPLE:
    #  maxLoanReached: 'You have reached you max loan limit of : $%maxloanable%.'
    #  this is OK:   maxLoanReached: 'The limit of $%maxloanable% has been reached.'
    #  this is NOT OK:   maxLoanReached: '%player% have reached you max loan limit of : $%maxloanable%.'

    hasNotRegistered: 'You have not been registered, please register first, Thank You.'
    wrongPassword: 'The password you have entered is invalid.'
    alreadyRegisterd: 'You have a card already.'
    notEnoughCashtoPay: 'You did not have enough cash.'
    commandDidntSayAll: 'Error command did not say all'
    DebtCantBePaidItsZero: 'You can not pay any more your debt is : $0'
    payAmountLessThanZero: 'Your pay amount is less than 0'
    couldNotFindReward: 'Could not find that reward'
    loanLessthanZero:  'Loan amount less then 0'
    notEnoughPoints: 'You dont have enough points'
    wrongPin: 'You entered in the wrong pin.'
    payAmountOverDebt: 'Couldnt pay $%payamount% a but we paid $%debt% aka the rest of your debt.'
    maxPointsReached: 'Your new total points is the same, you have reached the max per day : $%point% '
    wantLoanLargerThanLimit: 'Loan amount is larger than your limit , your limit is: $%maxloanable%'
    dontHaveEnoughToPayAllDebt: 'You do not have %debt% in your account.'
    maxLoanReached: 'You have reached you max loan limit of : $%maxloanable%.'
    foundPin: 'HEY luckily the IT guys found you pin:'
    registered: 'You have been registered, your pin is:'
    youHaveZeroDebtpPayInZeroDays: 'You owe: $0  you have 0 day(s) to pay up'
    pleaseWait: 'Please wait a moment...'
    closedGUIMenu: 'You have closed the GUI menu'
    joinMSGNoDebt: 'You do not owe any debt'
    autoPayMSG: 'You payed %auto% automatically.'
    newTotalPoints: 'Your new total points is : $%point%'
    moneyIsBeingAdded: 'Money is being added to your account : $%loanamount%'
    overDeadLine: 'You are over the deadline date ,you now owe: $%debt% you are %timeover%  day(s) over'
    youOwnAmountInDays: 'You owe: $%debt% you have  %daysLeft% day(s) to pay up'
    howMuchIsPaidOff: '$ %payamount% has been paid off.'
    youHavePoints: 'You have ▶%point%◀ points'
    pointsYouCanGet: 'You can get %reward% for %pointcost% points'
    pointsDescription: 'Description: %rewarddes%'
    youGotReward: 'Congrats %player% you have received the reward of %reward% for %pointcost% points'
    joinMSG:  'You own $ %debt%'




 
**Example of the Reward file :**

    rewards:
      rank1:
        name: MOD
        cost: 100
        command: manuadd %player% moderator
        description: Get mod :D
    
      rank2:
        name: Gold
        cost: 50
        command: give %player% gold_block 10
        description: Get 10 Gold Blocks 

 
