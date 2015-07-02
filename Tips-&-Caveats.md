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

## Redirects

In some cases, you'd like to redirect users assigned to one variant to a different page. Say, one variant shows the regular registration page, and another variant shows your new one. In this case, you'd want to do the following:

1. Redirect as fast as possible. i.e. In this case, *don't* wait for DOM load to complete (see above).
2. To make sure users won't see a flash of the page you're redirecting from, you should try to hide the content. Whilst the redirect happens as quickly as possible, the browser keeps loading the page.

Here's an example snippet

```javascript
var hide_page = function() {
  // note: we're using plain-javascript here to avoid waiting for jQuery to load
  var style = document.createElement('style');
  style.setAttribute('type', 'text/css');
  style.innerHTML = 'body{ display:none; visibility:hidden; }';
  document.head.appendChild(style);
};

var redirect_experiment = new AlephBet.Experiment({
  name: 'my redirect experiment',
  variants: {
    original: function() { /* do nothing */ },
    redirect: function() {
      window.location = '/new/page';
      hide_page();
    }
  }
});
```