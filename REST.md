REST (REpresentational State Transfer) is an architectural style for developing web services. REST is popular due to its simplicity and the fact that it builds upon existing systems and features of the internet's HTTP in order to achieve its objectives, as opposed to creating new standards, frameworks and technologies. [(Source)](https://searchapparchitecture.techtarget.com/definition/REST-REpresentational-State-Transfer)

***

* REST provides a definition of a “resource”.
* Resources are just concepts.
* URLs tell the browser that there's a concept somewhere.
* We need some way of having one machine tell another machine about a resource that might be on yet another machine.
* If everything that machines need to talk about has a corresponding URL, you've created the machine equivalent of a noun. 
* URLs let all of these systems tell each other about each other's nouns.
* Polymorphism says that different nouns can have the same verb applied to them.
* HTTP is actually a general purpose protocol for applying verbs to nouns.
* Whether the noun is an image, text, video, an mp3, or a slideshow, HTTP protocol can GET all of those things the same way given a URL.
* Ideally, every URL would have a human readable and a machine readable representation. When a machine GETs the resource, it will ask for the machine readable one. When a browser GETs a resource for a human, it will ask for the human readable one.
* RESTful web frameworks like Ruby on Rails decide how to best model the data.

