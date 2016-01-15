# Kidner Solution
***


<center>_“Kidner is a platform that helps people finding match for kidney exchange. It's a global database, Blockchain-based, and secured with cryptographic tools.”_ </center>

# **The Problem**

**Alice has kidney problems**: she needs a transplant. 
Luckily, Bob is willing to give her one of his kidneys, but the problem is that Alice and Bob are not a match from a medical perspective.
Carol has kidney problems too, she needs a transplant and Dave is willing to give her one of his kidneys. But same problem: they are not a match.
However, Carol and Bob are a match and Alice and Dave too! **Each pair can help the other.**

# **The Importance**

Being on **dialysis is terrible **and **expensive**.About **60 billion** is spent in the US each year on kidney healthcare. 28% of Medicares budget. [Take a look at these [numbers](http://mcdermott.house.gov/index.php?option=com_content&view=article&id=381&Itemid=62), it speaks for itslef]
101 thousand Americans are on the transplant list with around **20 dying per day** because they do not get a transplant. **Transplants are overall much cheaper than ongoing dialysis.**
That is _just_ the US, but it is a **real worldwide problem**. And the US is one of the better countries at it.

# **The Blockchain**

Dublin hosted the first european [Blockchain Hackathon ](https://blockchain-hackathon.com/)! And we decided to form a team around the idea of a Kidney Pair Exchange Pool. Enough people understood that this was designed to be an altruistic system and the idea got enough support for me to form a team.
The blockchain is a distributed database with no central authority. Past blocks in the chain cannot be modified. The front end and blockchain smart contracts described below were developed by me and the team who joined me over the course of this weekend.

# **The Solution**

## **Front End**

A Doctor, Recipient and Donor enter their details into the system. These are medical information. Information needed for matching like age, bloodtype and antigens. And public and private keys.

add image 1


At the end of the process you get a certificate that the patient can find on the Ethereum blockchain. Alvin Roth says that private hospitals in the US sometimes keep easy to match recipients off the national kidney database to prevent having to share income with another hospital where another kidney pair attend.

add image 2


## **Back End**

No unencrypted personal information enters the blockchain. The doctor, recipient and donor information is encrypted on the doctors desktop computer and is loaded onto the blockchain as a smart contract certificate in that form. We used Ethereum as our blockchain because of the smart contracts that can be run on it.


add image 3

We then made another smart contract to check for matching certificates in the blockchain. The comparison is done between encrypted data. At the moment the encryption is naive,  we did not implement full homomorphic encryption given the time constraints.

The use of blockchain technology here allows people to see that the matching mechanism is transparent. And discourages queue jumping as when people entered the chain is unfalsifiable.

add image 4


Once the match is made the matching certificate is shared and contact details given. the doctors can now arrange a swap in a similar way to how it takes place today.
The github code for the front end, Ethereum interface and smart contracts


# **Result**

In a weekend hackathon we learned enough Ethereum tech to  make a proof of concept of how to add kidney pairs to a blockchain. And run a comparison contract over encrypted private data on the blockchain.

The aim of this is to allow the pool of potential matches to be increased. Including across borders in a way that does not require trust in a centralised authority.

There was a nice writeup about our app in the Dublin Globe "Block Party: Europe’s Biggest Blockchain Hackathon" <a href="http://www.dublinglobe.com/ecosystem/block-party-dublins-blockchain-bonanza">[See Here]</a>.


