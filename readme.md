

Subject: How to Build and tear down an EC2

Document Type: Instructions

Author: Jason Cramer

Build

1. Log in to Amazon AWS console
2. Search/Find EC2
3. Find Security Group
4. Create New Security Group
	- Name
	- Description (Same as name)
	- Inbound rules: Type-HTTP, Source- Anywhere IVP4, Description
	- Inbound Rules: Type, Traffic, Port should all be ALL
	- Outbound Rules: Dont Change
	- Tags if you want for organizational purposed
6. Click Instance
7. Launch Instance
8. Name Instance
9. Create Key Pair (Use same name as instance name)
10. Select Existing Security Group
11. Expand Advanced details
12. Copy EC2 Script from forked Theo’s Getup
13. Paste Script into User Data
14. Launch Instance
15. Click instance link
16. Copy Public DNS
17. turn into public link with http://



Teardown

1. Check instance
2. Click instance state
3. Click terminate


