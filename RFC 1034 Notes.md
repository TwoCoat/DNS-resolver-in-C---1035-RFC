# 1. Status 
- It is recommendend to read 1034 before diving into 1035. 
- The important things to think about are: functions, data types, queries, responses and classes.
- Because of internet's extensive nature some features are experimental and should be used with caution and the RFC mentions that the values given in examples are primarily for learning purposes.
# 2. Introduction 

- ## 2.1.  The history of domain names

	- Host name to address mappings were maintained by the Network
     Information Center (NIC) in a single file (HOSTS.TXT) -> the greatest problem with this approach were all the requests that overwhelmed the NIC for respective addresses of host services needed. 
     Due to centralized nature of saving host addresses, organizations were forced wait for NIC to change their address in HOSTS.TXT file to new ones.
     - Several ideas came up as future improvements, such as use of dots "." to separate hierarchy levels of domain names. Terms "domain" and "domain names" are used without referring to DNS, but much rather name with structure indicated by dots.
    
- ## 2.2. DNS design goals

	- consistent name space which will be used for referring to resources - names should not be required to contain network identifiers, addresses, routes, or similar information as part of the name.
	- due to sheer size of database it must be maintained in a distributed manner; there should be a mechanism for deleting and creating names
	- names should be applicable and used to retrieve other types of data; queries can be limited to a single type and all data associated with a name has a tag.
	- there should be support for different protocols and network formats so the name spaces can be useful in dissimilar networks and applications. DNS should tag data with a class as well as a type
	- name server transactions should be independent of the communications system that carries them
	
- ## 2.3. Assumptions about usage

	- even though the vast majority of data will change slowly over time system should be able to deal with subsets that change often
	- "Access to information is more critical than instantaneous updates or guarantees of consistency" "The general model is that copies are distributed with timeouts for refreshing." presumably referring to TTL in this context. "When updates are unavailable due to network or host failure, the usual course is to believe old information while continuing efforts to update it."
	- in a case of being presented with a query that cannot be answered correctly a name server can take a course of actions implemented in 2 ways: first one is ITERATIVE where the name server tells the user to refer to another server whilst the second is RECURSIVE where the server pursues the query onwards by asking another server. "The domain system requires implementation of the iterative approach, but allows the recursive approach as an option."
	- something about master files which I did not grasp
	
- ## 2.4. Elements of the DNS

	-  "The DOMAIN NAME SPACE and RESOURCE RECORDS, which are specifications for a tree structured name space and data associated with the names." "A query names the domain
     name of interest and describes the type of resource information that is desired." Domain name space is organized into one big tree (data structure)
	- NAME SERVERS are server programs which hold information about the domain tree's structure and set information. In general a particular name server has complete  information about a subset of the domain space for which spaces it is an AUTHORITATIVE SERVER, and pointers to other name servers that can be used to lead to information from any part of the domain tree.  Authoritative information is organized into units called ZONEs.
	- RESOLVERS are programs that gather information from name servers in response to client requests. 
# 3. DOMAIN NAME SPACE and RESOURCE RECORDS

- ## 3.1. Name space specifications and terminology
	- The domain name space is a tree structure.  Each node and leaf on the tree corresponds to a resource set (which may be empty). Leaves and nodes have the same use, thus they are no different from each other. 
	- Each node has a label, which is zero to 63 octets in length.  Brother nodes may not have the same label, although the same label can be used for nodes which are not brothers.  One label is reserved, and that is the null (i.e., zero length) label used for the root.
	- The domain name of a node is the list of the labels on the path from the node to the root of the tree.  By convention, the labels that compose a domain name are printed or read left to right, from the most specific (lowest, farthest from the root) to the least specific (highest, closest to the root).
	- To simplify implementations, the total number of octets that represent a domain name (i.e., the sum of all label octets and label lengths) is limited to 255. 
	- A domain is identified by a domain name, and consists of that part of the domain name space that is at or below the domain name which specifies the domain.  A domain is a subdomain of another domain if it is contained within that domain.  This relationship can be tested by seeing if the subdomain's name ends with the containing domain's name. For example, A.B.C.D is a subdomain of B.C.D, C.D, D, and " ".