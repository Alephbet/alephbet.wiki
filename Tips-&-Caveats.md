# Tips & Caveats

This wiki page is meant to collect some tips on using or extending AlephBet, as well as caveats or things to be aware of or avoid.

## DOM ready state

Whilst you can create and run AlephBet experiment anywhere, it's probably best to wrap your experiments and goals inside `$(document).ready(function() {...});` or similar, to make sure that the DOM was loaded before running experiments. For experiments, this would avoid trying to modify some elements on the page before it's there. For goals that can run without waiting (e.g. goals that check visits to a particular page), it's important to ensure the experiment started running. Otherwise, the goal completion will be lost.

An example:

```javascript
var visited_homepage = new AlephBet.Goal('visited home page');

// defining the experiment after DOM was loaded
$(function() {
  var experiment = new AlephBet.Experiment({ /* ... */ });
  experiment.add_goal(visited_homepage);
});

// BAD: this might complete before the experiment was linked to the goal
if (window.location.href.match(/\/$/)) visited_homepage.complete();
```

Wrapping both goals and experiments inside the ready state function should fit most use-cases and be safe. So the example above should look like this:

```javascript

// defining the experiment after DOM was loaded
$(function() {
  var visited_homepage = new AlephBet.Goal('visited home page');
  var experiment = new AlephBet.Experiment({ /* ... */ });
  experiment.add_goal(visited_homepage);
  if (window.location.href.match(/\/$/)) visited_homepage.complete();
});
```