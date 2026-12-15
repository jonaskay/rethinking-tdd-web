## Foreword 

My very first encounter with automated tests was at university, where we were taught how to write automated tests for our Python modules. I enjoyed the feeling of seeing how I could verify the behavior of my module automatically and how the red-green-refactor cycle suggested a clean, structured way to approach programming tasks of any size.

But writing these tests also felt weirdly harder than writing the modules themselves. I had to think beforehand about what I actually wanted out of my module and how I wanted to compose it. If I jumped straight to implementation, I didn’t have to worry about any of that. I could just figure out the solution as I went.

After that experience, I didn’t touch automated tests for years. I ended up pursuing a “business” career instead of a “development” career, and my real-world coding was limited to Visual Basic for Applications for different Excel files. Even though writing VBA is no less programming than writing Python, let’s just say that working with VBA feels more like software improvisation than software engineering, and automated tests don’t really have a place in that world.

But then I realized that even though I might not be the world’s best programmer, programming was what I wanted to do. This was when I was introduced once more to automated tests. I was building web apps in the world’s tiniest apartment while trying to complete my master’s thesis. Since I had much more fun writing code than writing academic text, the thesis took quite a long time to get done.

I used the book *Ruby on Rails Tutorial* by Michael Hartl to learn how to build full web applications with Ruby on Rails. The book contains automated tests, but I was so eager to build features that I thought learning how to write tests for Rails apps would simply slow me down. So I skipped all the testing sections.

Then I released my very first web app for university students to share past exams from their courses to help others prep better. As I started expanding existing features and adding new ones that somehow connected to existing ones, I noticed that I would often end up breaking things. This meant that I had to do a lot of manual testing to make sure that I could push my new features without breaking everything in the app. Some of the features required me to manually set up test data and click through many things before I could test the new thing that I really needed to test.

At this point, I realized that the shortcuts I had taken with automated tests were now costing me much more time. So I reread *Ruby on Rails Tutorial*, but this time I wrote the automated tests as well. The next web app I started building had tests from day one, and things were so much easier this time.

This is how I imagine most people come to realize the value of automated tests: regression testing. These tests remove mundane manual testing tasks and let us push changes with greater confidence that we haven’t broken anything else.

Later on, I learned about a productivity hack related to testing where you first write the full integration test for a new feature and use the error messages from that integration test to see what needs to be done next. This approach kept me moving even when I was feeling distracted, as the integration test would always tell me what to work on next. Having moved from hacking together my own web apps to working at a software consultancy, I noticed that some of my colleagues could probably have used this approach to manage their work better as well.

This meant that regression testing was no longer the only thing that made automated tests valuable to me: tests also helped me break big programming challenges into small, actionable steps.

As I started reading and watching more about how others thought about testing, I learned how heavily certain testing practices influence the way you design your software. This was already happening in my own work, of course, but I hadn’t realized it. Diligent test writing helped me avoid building overly large modules or modules with too many dependencies on other modules, as these kinds of structures would have resulted in very cumbersome tests with extensive setup steps.

Finally, I had learned that the value of automated tests wasn’t limited to regression testing and productivity. They also contributed to good design practices.

These tests that we think are all about catching bugs help us with many other things as well. This book is about how automated tests bring value to managing specifications. As our agents do more and more work for us, we start accumulating much more comprehension debt than we are used to. Some of us think that perhaps this comprehension debt is a perfectly fine thing to accumulate, even though it makes us feel uncomfortable. But some of us think that software teams that keep this debt under control will outperform teams that don’t, both in terms of job satisfaction and delivered value.

Unfortunately, the common test-driven development practices of red-green-refactor cycles and outside-in testing don’t translate directly to settings where coding agents do the coding instead of us. I’ve written this book for TDD practitioners like me who are wondering what’s next for TDD. The first part of the book discusses the theory and motivation behind some of these new practices. The second part provides a concrete example of how to build software with a distributed architecture using this approach.
