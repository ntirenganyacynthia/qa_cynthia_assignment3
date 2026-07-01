


What I Learned About Cypress Automation


I learned how to use Cypress to write clean and reliable web tests. I also learned how to group my tests using describe() and it() blocks. I also learned how hooks like beforeEach() and afterEach() help prepare and clean up the page automatically.

By practicing with basic commands like .click(), .type(), .select(), and .check(), I found out how easy it is to act like a real user on forms, dropdowns, and checkboxes. Finally, I learned that using unique IDs or custom data attributes (data-cy) is the best way to find items on a page. These special tags keep tests from breaking even if the website design updates later.



            
            PERSONAL  REFLECTION 



The easiest concept to understand during this assignment was the core test layout structure using describe() and it(), alongside basic command chains like cy.visit(), cy.click(), and cy.type(). Because Cypress uses highly readable, semantic language, writing a functional script to interact with regular page fields felt intuitive. The framework provides instant visual feedback in the test runner, which made tracking how fields were populated and buttons were clicked very straightforward.

Conversely, the most challenging part of the project was managing complex browser interactions, specifically handling multi-tab navigation and asynchronous file uploads. Because Cypress runs directly inside the browser execution loop, adapting to its sandbox security restrictions required a shift in mindset. Learning how to manipulate the Document Object Model (DOM) directly by removing structural link attributes like target="_blank" to bypass new tabs felt less like normal automation and more like programmatic web manipulation. Additionally, mastering the difference between implicit command retry-ability via .should() assertions and handling raw JavaScript values inside an .then() block using expect() forced me to think more deeply about how Cypress handles asynchronous code execution.

Overcoming these structural hurdles ultimately helped me appreciate Cypress's architectural design. Moving away from rigid, hardcoded wait states like cy.wait(5000) toward robust, dynamic alternatives like explicit element timeouts and element visibility assertions has drastically improved my understanding of how to build fast, reliable, and production-ready automation testing pipelines.



