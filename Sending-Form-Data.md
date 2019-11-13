# Never Trust Your Users!

Sad, but true. Sending data to a server is like opening a door to possible security threats, and it sounds as though there are more than enough entities out there looking for these opportunities. The cyberspace world seems impossibly large, so much so that it's hard to imagine someone targeting or utilizing your own work, but I suppose everyone that was on the receiving end felt that same way. 

**Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF)** both involve injecting client-side scripts into web pages, and both are related to control and information. XXS is a method to bypass certain security features and CSRF can grant access to higher level privileges. 

From the [reading](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data): "XSS attacks exploit the trust a user has for a web site, while CSRF attacks exploit the trust a web site has for its users."

**SQL Injection** occurs when malicious SQL statements are entered into an entry field with the intent that the database will be tricked into executing the code. The results can be devastating, depending on the intent of the code. And if you think it's not something you'll ever encounter: "In a 2012 study, it was observed that the average web application received 4 attack campaigns per month, and retailers received twice as many attacks as other industries. [(source)](http://www.imperva.com/docs/HII_Web_Application_Attack_Report_Ed4.pdf) 

