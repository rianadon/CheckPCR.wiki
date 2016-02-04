Since the readme is way too cluttered, I've moved this to the wiki.
The following info is displayed in FAQ format because I'd rather not write an essay on it.

##### Why doesn't the online version of Check PCR communicated directly with PCR like the extension does?
This is because of a great security measure on web browsers called the same-origin policy, which basically prevents one website from accessing data from another website. So, a malicious website couldn't load mail.google.com, along with its cookies (how your logged in session is remembered), and have access to all your emails.

##### So how does Check PCR get your assignments from PCR?
Whenever a browser loads a webpage, it sends a request to the server hosting the webpage, which performs some action (typically reading the page you requested from its hard drive) and sends something back (typically that file). When Check PCR's server is asked to load your assignments from PCR, however, the browser sends a request to the server that also contains your credentials, then the server sends a request to PCR with these credentials, which replies back with your assignments, which are then sent to your browser.

Because the browser is always sending requests to Check PCR's server, it can retrieve your assignments from PCR and satisfy the same origin policy.

##### What is going on in the program?
You'll have to trust me on this one, but if you set it to not remember you, the program will just send a request to PCR, then remove all the formatting that makes the page look pretty and not just a blob of text, and send a blob of text (more specifically a JSON document) back.
If you set it to remember you, it will encrypt your username and password and store them on the server. If it detects that you are not logged in, it will decrypt them, send them to PCR, and proceed as above.