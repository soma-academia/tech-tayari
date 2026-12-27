---
id: j-web
track: junior
code: C10
name: How the Web Works
part: Domains, DNS & HTTPS
cbe: strand
strand: Grade 7–9 · How the web works: domains, DNS & HTTPS
video: 5o8CwafCxnU
video_title: The Internet: IP Addresses & DNS
video_channel: Code.org
explainer: dns-lookup
---

# C10 · How the Web Works

## Read

### 🔗 Websites vs the internet

The internet is the network of connected computers. The World Wide Web (WWW) is the pages and sites you view with a browser, which ride on top of the internet. The web is one of many things the internet carries.

### 🏷️ Domain names

Computers find each other by IP (Internet Protocol) address (numbers), but numbers are hard to remember. A domain name like safaricom.co.ke is a friendly label for a website. Names end in parts like .com, .org, or Kenya's .ke / .co.ke.

### 📖 DNS: the internet's address book

DNS (Domain Name System) turns a domain name into its IP address — like a phone contact list turning a name into a number. When you type a site, your device asks a DNS resolver 'what's the IP for this name?' and gets an answer, usually in milliseconds.

### 📨 Loading a page: request & response

Your browser sends an HTTP (HyperText Transfer Protocol) request to the site's server ('please send me this page'). The server replies with an HTTP response containing the page — text, images and code — which the browser puts together and shows you.

### 🔒 HTTP vs HTTPS

HTTPS (HyperText Transfer Protocol Secure) is HTTP with encryption (TLS): the data is scrambled so others on the network can't read or change it. Many browsers show a padlock for HTTPS; Chrome shows a small settings icon instead. Both open details about the connection. On plain HTTP, browsers warn 'Not secure': never enter a password or pay there.

### 🛡️ Trust and certificates

A site's certificate is issued by a trusted authority after checking that the site controls its domain name. It confirms you're really connected to safaricom.co.ke, if that is the name in the address bar. It doesn't prove the owner is honest: phishing sites can get certificates for look-alike names, so check the address carefully.

## Listen

- The internet is the network; the web is the pages you view in a browser.
- Computers find each other by IP address, but numbers are hard to remember.
- A domain name like safaricom.co.ke is a friendly label for a site.
- DNS turns that name into its IP address, like a contact list turning a name into a number.
- Your browser sends a request; the server sends back the page. Request and response.
- HTTPS adds encryption so others can't read or change your data.
- A certificate proves you're connected to the name in the address bar, not that the site is honest. Check the address!

## Mission: Look under the hood of the web

- Open a website and click the padlock (in Chrome, the settings icon beside the address). Find the certificate and see which domain it was issued to.
- With a grown-up, open Command Prompt/Terminal and run: nslookup safaricom.co.ke  — note the IP address it returns.
- Compare two site addresses and explain which looks genuine and which could be a look-alike phishing name.

Question: An IP address DNS returned, and one tip for spotting a fake look-alike address.

### Task: order
Label: What happens when you open a website? Tap the steps in order.
1. You type www.ecitizen.go.ke and press Enter
   > Names are easy for people to remember. Computers need numbers.
2. Your device asks a DNS server: what is the IP for this name?
   > DNS is the internet's address book.
3. DNS replies with the site's IP address
   > Now your device knows which server to talk to.
4. Your browser connects to that IP and sets up HTTPS
   > HTTPS encrypts the connection, so others on the network can't read it.
5. The server sends the page back and your browser shows it
   > Request, then response. That is how every page loads.

### Task: pick

#### Which address is most likely the REAL KRA iTax site?
- [ ] itax-kra.go.ke.login-help.com
- [x] itax.kra.go.ke
- [ ] kra-itax.co
- [ ] itax.kra.go.ke.verify.xyz
Why: Read the domain from the right: .go.ke is for the Kenyan government. The others really end in login-help.com, .co or verify.xyz.

#### Which address is a FAKE look-alike?
- [ ] www.google.com
- [ ] mail.google.com
- [x] www.g00gle.com
- [ ] www.google.co.ke
Why: Zeros swapped in for the letter o is a classic trick. google.co.ke is Google's real Kenya site.

#### What does HTTPS (the padlock in some browsers) prove?
- [x] The connection to the named site is encrypted
- [ ] The site is honest and safe
- [ ] The site is run by the government
- [ ] The site has no viruses
Why: HTTPS protects your data on the way. Scam sites can have a padlock too, so always check the domain.

## Quiz

### The World Wide Web is...
- [x] The pages and sites you view in a browser
- [ ] The same thing as the whole internet
- [ ] The cables that carry data between countries
- [ ] The company that connects your home online
Why: The internet is the network of connected computers; the web is one service that runs on it, alongside things like email.

### A domain name (like safaricom.co.ke) is...
- [x] A friendly name that points to a website
- [ ] The secret password for a website
- [ ] The number that identifies the server
- [ ] The type of file that a web page is saved in
Why: Computers find servers by IP numbers, which are hard to remember, so we use names like safaricom.co.ke and let DNS look up the number.

### DNS turns a domain name into...
- [x] An IP address
- [ ] An encrypted link
- [ ] A web page
- [ ] A security certificate
Why: Like a contact list turning a name into a phone number, DNS looks up the IP address of the server that hosts the site.

### When you open a page, your browser sends the server an...
- [x] HTTP request
- [ ] HTTP response
- [ ] DNS reply
- [ ] SMS message
Why: The request asks for a page; the server answers with an HTTP response that carries the text, images and code to show it.

### HTTPS is different from HTTP because it...
- [x] Encrypts the data sent
- [ ] Makes pages load with no internet
- [ ] Is always slower
- [ ] Uses a shorter, faster web address
Why: With HTTPS, TLS scrambles the data so others on the network, such as on public Wi-Fi, can't read or change it.

### HTTPS in a site's address means...
- [x] The connection to that domain is encrypted
- [ ] The site is trustworthy and cannot be a phishing scam
- [ ] The page has been checked for viruses by the browser
- [ ] The website is free to use and has no adverts
Why: HTTPS shows the traffic is encrypted and the certificate matches the domain; it does not prove the owner is honest, so still check the name.

### A phishing site often uses...
- [x] A look-alike domain name
- [ ] The company's exact official domain
- [ ] A .go.ke government address
- [ ] A slower connection than real sites
Why: Scammers can't use the real domain, so they pick names that look close, like kra-itax.co, hoping you won't read carefully.

### You should NEVER enter a password on...
- [x] Plain HTTP (marked 'Not secure')
- [ ] HTTPS on the official domain
- [ ] A site you reached by typing its address
- [ ] Your bank's HTTPS app
Why: Over plain HTTP your password travels unencrypted, so anyone on the same network, such as public Wi-Fi, could read it.

### In the URL 'https://techtayari.co.ke', which part is the Top-Level Domain (TLD)?
- [x] .ke
- [ ] https
- [ ] techtayari
- [ ] .co
Why: Read a domain from the right: the last part, .ke for Kenya, is the top-level domain, then comes co.ke for companies, then techtayari.co.ke.

### When a DNS cache stores an address lookup locally, it...
- [x] Speeds up later visits by skipping a repeat lookup
- [ ] Saves a copy of each page's images and text
- [ ] Makes the website's server respond more slowly
- [ ] Encrypts the lookup so nobody can see it
Why: Your device remembers the name-to-IP answer for a while, so the next visit can connect straight away without asking a DNS server again.
