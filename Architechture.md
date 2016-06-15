Service/Factory:
There is a single service that handles the connection to OMDB and the DOM. Uses promises ($q) to handle Asynchronous calls to API.

Controllers:
These are pretty straight forward and handle most of the logic. There is a Highcharts Config setup in the DetailsCtrl that works with highcharts-ng and the directive in the DOM.

App.js:
One parent route with child routes for individual sections etc.

Protractor.js:
For unit testing and e2e testing