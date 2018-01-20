
This is a rapidly evolving project and the testing likewise has evolved trying to keep up.

* This post is from a guy who got me going with Ionic 2 and Ionic's Test Bed. He has evolved his testing to keep up and this is his latest (as of early 2018): http://lathonez.com/2018/ionic-2-unit-testing/
* Then I found that we need to test components different from services (don't use the Test Bed for services).
* In the meanwhile, Ionic came up with a recommended set of tools which align well with Lathonez, but fall short as Lathonez points out.

There's also this:
* Running as an App on a Browser device: https://medium.com/@leetheguy/the-best-way-to-debug-an-ionic-app-on-a-device-79833bef5d1d

There's also Asynchronous and Synchronous testing

Can't forget Angular's recommendations for testing: (https://angular.io/guide/testing) 

Finally, I'm using a Gherkin-based tool called Behave (in Python) for end-to-end Behavior testing. This tool allows tying into Selenium's Web Driver for interacting with DOM models while providing a Domain-specific language for user-oriented testing.

At some point, I'll explain what is on this diagram:

![Ionic Front-end Testing options](https://raw.githubusercontent.com/jettmarks/clueRide-angular/master/cluerideDocs/ionic-front-end-testing-options.png)

