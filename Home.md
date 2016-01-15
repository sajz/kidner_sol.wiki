# Kidner Solution
***


<center>_“Kidner is a platform that helps people finding match for kidney exchange. It's a global database, Blockchain-based, and secured with cryptographic tools.”_ </center>

# **The Problem**

**Alice has kidney problems**: she needs a transplant. 
Luckily, Bob is willing to give her one of his kidneys, but the problem is that Alice and Bob are not a match from a medical perspective.
Carol has kidney problems too, she needs a transplant and Dave is willing to give her one of his kidneys. But same problem: they are not a match.
However, Carol and Bob are a match and Alice and Dave too! **Each pair can help the other.**

# **The Importance**

Being on **dialysis is terrible **and **expensive**.About **60 billion** is spent in the US each year on kidney healthcare. 28% of Medicares budget. **[Take a look at these striking [numbers](http://mcdermott.house.gov/index.php?option=com_content&view=article&id=381&Itemid=62)]**
101 thousand Americans are on the transplant list with around **20 dying per day** because they do not get a transplant. **Transplants are overall much cheaper than ongoing dialysis.**
That is _just_ the US, but it is a **real worldwide problem**. And the US is one of the better countries at it.

# **The Blockchain**

Dublin hosted the first european [Blockchain Hackathon](https://blockchain-hackathon.com/)! 
We decided to form a team around the idea of a **Kidney Pair Exchange Pool** that was brought by one of us (@DavidCurran). Enough people understood that this was designed to be an **altruistic system **and the idea got enough support to form a motivated team around it.

The blockchain is a distributed database with **[no central authority](http://www.economist.com/news/leaders/21677198-technology-behind-bitcoin-could-transform-how-economy-works-trust-machine)**. Past blocks in the chain cannot be modified: when something is stored on the blockchain, it stays there **forever**. 
The **front end** and **blockchain smart contracts** described below were developed by our team over the course of this weekend.

# **The Solution**

## **Front End**

### _Filling the **Certificate**_
Donor, Patient and Doctor meet at the Doctor's office. They are connected through the doctor's computer on the hospital VPN with direct access to the hospital database, so it’s secured.
They will, each at a time, sign a certificate that states 3 things:
+ **Donor** is willing to **give** a kidney 
+ **Patient** is willing to **accept** the kidney
+ **Doctor** agreed that Patient **health is okay** and that it is ok for him to have a transplant & Donor health is okay and it’s ok for him to give a kidney.
**Public and Private keys** are generated as a pair for each of them to **sign the certificate** (multisig). 

The important thing is that during this process, the Doctor fills the form of its patients with the **medical information** that is needed for **matching** directly through our interface.

_Example : birth_date, bloodtype and antigens._

add image 1

### _ Success! The **Certificate has been issued** on the Blockchain_
At the end of the process, the certificate is issued and can be found at its **address **on the **Ethereum blockchain**. 
**[Alvin Roth](http://www.amazon.co.uk/Who-Gets-What-Hidden-Matchmaking/dp/000752076X)** says that private hospitals in the US sometimes keep _easy-to-match_ recipients off the national kidney database to prevent having to share income with another hospital where another kidney pair attend. This is from a patient perspective really absud because these "easy-to-match" recipients will now have to wait for this match that benefit to hospital.

Our solution also aims at more fairness and preventing those kind of bad practices.

add image 2


## **Back End & Blockchain**

The doctor, recipient and donor information is encrypted on the doctor's desktop computer (in the hospital).
**All the medical information that enters the Blockchain is heavily encrypted**.
It makes it **impossible** for a person to look at the Certificate's data on the blockchain and understand what it means (bloodtype, antigens etc.) _while _making it **possible **for our **Smart Contract to find matches**! 
No third party accesses to the data, there is no **jumping the queue **or anything. 
The process is automated and autonomously done by the matching algorithm.
This "trick" is allowed by **cryptographic encryption techniques**.

add image 3

_### The **Matching Algorithm**_
We then made another smart contract to check for matching certificates in the blockchain. The comparison is done between encrypted data. At the moment the encryption is naive,  we did not implement full homomorphic encryption given the time constraints.

The use of blockchain technology here allows people to see that the matching mechanism is transparent. And discourages queue jumping as when people entered the chain is unfalsifiable.

add image 4


Once the match is made the matching certificate is shared and contact details given. the doctors can now arrange a swap in a similar way to how it takes place today.
The github code for the front end, Ethereum interface and smart contracts


# **Result**

In a weekend hackathon we learned enough Ethereum tech to  make a proof of concept of how to add kidney pairs to a blockchain. And run a comparison contract over encrypted private data on the blockchain.

The aim of this is to allow the pool of potential matches to be increased. Including across borders in a way that does not require trust in a centralised authority.

There was a nice writeup about our app in the Dublin Globe "Block Party: Europe’s Biggest Blockchain Hackathon" <a href="http://www.dublinglobe.com/ecosystem/block-party-dublins-blockchain-bonanza">[See Here]</a>.


