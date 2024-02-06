### oTree
This example showcases a communication for two groups of two participants. The communication open in a new browser tab, which is closed after 35 seconds while the actual communication duration is set to 30 seconds. Participants return to the oTree tab after the communication and can advance with the experiment. 

#### `__init__.py`
```python
from otree.api import *

class C(BaseConstants):
    NAME_IN_URL = 'MTVE_Example'
    PLAYERS_PER_GROUP = 2
    NUM_ROUNDS = 1
    # CHANGE ROOM URLS
    URL_GROUP_1 = 'Room 1 URL' 
    URL_GROUP_2 = 'Room 2 URL' 

class Subsession(BaseSubsession):
    pass         
class Group(BaseGroup):
    pass
class Player(BasePlayer):
    pass

### PAGES ###

class Wait(WaitPage):
    pass

class Communication(Page):
    @staticmethod
    def js_vars(player):
        return dict(
            id = player.id_in_group,
            url = C.URL_GROUP_1 if player.group.id_in_subsession == 1 else C.URL_GROUP_2
            )

page_sequence = [Wait,Communication]
```

#### `Communication.html`
```html
{% extends "global/Page.html" %}
{% load otree static %}
{% block title %}
    Videocommunication 
{% endblock %}
{% block content %}
<script>
    let delay = (js_vars.id == 1) ? 0 : 2000;
    // make sure that the duration here is longer than the room duration, i.e. the room needs to be closed before the tab gets closed
    let duration = 35000; 

    window.onload = function(){ setTimeout( function(){ startCommunication(); }, delay); };

    function showButton() { 
        document.getElementById("nextButton").style.display = "inline"; 
    }

    function startCommunication() {
        var newWindow = window.open(js_vars.url, "_blank");
        setTimeout(() => {
            try {
                newWindow.close();
            } catch (error) {
                console.error("Unable to close the tab:", error);
            }
        }, duration);

        setTimeout(() => showButton(), duration);
    }
</script>

<div id="nextButton" style="display:none">
    Please click on "Next" as soon as the video communication is finished.
    <br><br>
    {% next_button %}
</div>

{% endblock %}
```

***


### zTree
The videocommunication can be integrated into zTree by opening a browser tab using the external program function. The browser tab can be close the same way after a predefined time (i.e. a bit longer than the communication duration).