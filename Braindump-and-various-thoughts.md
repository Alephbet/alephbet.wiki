Hi,

While I'm discovering alephet, I'm going to write down here all the things that I find a bit surprising. It might be that there is a good reason to do it that way that I don't understand yet, a matter of personal taste or, hopefully, an opportunity to finetune the api before it gets viral;)


# existing syntax (the example)

    var button_color_experiment = new AlephBet.Experiment({
      name: 'button color',  // the name of this experiment; required.
      variants: {  // variants for this experiment; required.
         blue: {
           activate: function() {  // activate function to execute if variant is selected
             $('#my-btn').attr('style', 'color: blue;');
           }
        },
        red: {
          activate: function() {
           $('#my-btn').attr('style', 'color: red;');
           }
        }
      }
    });

##Are they other stuff that can be put in each variant beside the activate? 

I'd like to duck type so:

    var button_color_experiment = new AlephBet.Experiment({
      name: 'button color',  // the name of this experiment; required.
      variants: {  // variants for this experiment; if the attribute is a function, it's the activate
        blue: function() {  $('#my-btn').attr('style', 'color: blue;'); },
        red: function() {  $('#my-btn').attr('style', 'color: blue;'); }
      },
    });

## extra param in the activate()
I'd want to be able to use the name of the experiment and the name of the variant in the activate function, so

       activate: function(variantName, Experiment) {
         $('#my-btn').attr('style', 'color:'+ variantName;);
         console.log("Experiment "+ Experiment.name + " variant "+ variantName);  
       }

## link better the goal and the experiment

It feels like the goal is hanging away from the experiment, not sure why. I would find clearer to have


    var button_color_experiment = new AlephBet.Experiment({
      name: 'button color',  // the name of this experiment; required.
      variants: {  // variants for this experiment... }
      goals: {  
        'button clicked': function (goalName,complete) { $('#my-btn').on("click", function() {complete()}:}
      }
    });


