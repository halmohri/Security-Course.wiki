# What is security?

A good way to start thinking about security is to understand the term security problem. Any system has a set of usage requirements. For example, a road connecting two locations has an allowed speed range in one specific direction, sometimes during particular time intervals, along with registration and technical requirements regarding the type of vehicle that uses the road. There are many such requirements in a traffic system or other similar systems that we use in our daily lives. When traveling, airport authorities require travel documents, a ticket, and security monitoring before allowing passengers to board the flight. 

There are ways to go around the system's requirement in any scenario, and _violate_ the rules under which the system operates. 
For example, a driver chooses to go in the wrong direction, or a passenger attempts to bypass the security monitoring procedures at the airport. Both are _users_ of the system, know the rules that users must follow, and aim for violating the rules to achieve a specific objective. The violator could have financial motivations or aim to disrupt the system. In the context of security, we call these violations _attacks_ and the violators are either _adversaries_ or _attackers_. 
Adversaries use a procedure, a set of steps, to operate the system while violating the rules. For example, suppose that an adversary aims to bypass the security monitoring at the airport. To proceed to the gate for boarding, passengers must only have a single path that goes through the security monitoring area. If the airport security system has a flaw that allows two paths towards the gate, one with security monitoring and one without, the adversary can search for the second path, exploit it, and proceed to the gate without ever going through security monitoring. The system is thus vulnerable to an attack, and the attacker's path is an exploit for the vulnerability in the system design. 

To perform a systematic study of the concepts behind security, we use the definitions below. 

**System.** A _system_ provides services to a set of rules subject to regulations (rules). 

**Vulnerability.** Provided a system user exploits and operates a system by violating the rules that govern the system, the procedure that operates the system under the condition as mentioned earlier is a _vulnerability_. 

**Attacker.** An _attacker_ is a system user that aims to violate the system's rules by exploiting a weakness intentionally.  

Note that an attacker does not have to be a person. An attacker could be a person or a computer program that exploits the system. Also, a system does not need to be software. It could be a combination of software, hardware, and human operators. However, systems of interest here are primarily made of software components. For example, a web server has underlying hardware, a software stack, and a system administrator (human in the loop). Most of the problems that we deal with concern vulnerabilities in the software stack and methods to provide security. 

Security is a relative term. We cannot have absolute security or say we want to improve security without a contextual definition of security. Our approach in defining security is to start with a vulnerability and make our way towards security. That is, suppose that a system has no rules (for the sake of argument). For instance, we have a building that anyone could use at any time with no limit on usage. Then, our system is always secured against attacks since no attacks can be initiated (in the context of accessing the building) in the first place. But if we had to specify that anyone who enters the building must leave by 9 PM. If we leave the system description, any user can attack the system and remain past 9 PM. We have a security vulnerability if we install a security guard that forces users to leave before 9 PM, and our security guard does not strictly enforce the rule. With this system, the problem is to secure the system against intrusions that remain past 9 PM. If we could achieve that, we would have a relatively secure system. 
Systems are usually a lot more complicated. There are multiple ways to enter a system (e.g., ports to connect to a server), and thus there are various ways to bypass an _authentication_ guard. For example, a naive design of a mobile operating system may have a mechanism to unlock the system's screen using a personal identification number (PIN) code while leaving the system vulnerable to unauthenticated access through a universal serial bus (USB). This design fault leads to a severe vulnerability, allowing an adversary with physical access to the device to attack it. The mobile operating system can even be vulnerable to more _attack vectors_. For example, the system can run services to receive notifications, text messages, or mail. These services allow _remote intrusion_ to succeed if they suffer from authentication vulnerabilities.

According to [Saltzer & Shroeder](https://ieeexplore.ieee.org/document/1451869),  
"the term security describes techniques that control who may use or modify the computer or the information contained in it." 

Saltzer & Shroeder's definition of security is concise and elegant but we need to establish more and limit security in terms of the abilities of adversaries. Thus, we will modify the definition above to connect security with classes of vulnerabilities. 

**Security**. Techniques to protect a system's functions and data against specific classes of vulnerabilities that adversaries can exploit.

We will start by an overview of security principles given by Saltzer & Shroeder, followed by basic mechanisms for authentication, authorization, operating system security and protection, and security of computer network protocols. 
 