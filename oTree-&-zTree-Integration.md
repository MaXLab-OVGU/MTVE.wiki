### oTree
This example showcases a communication between two participants. The communication open in a new browser tab, which is closed after 30 seconds and the participants can advance to the next page.
#### `__init__.py`
```python
from otree.api import *

class C(BaseConstants):
    NAME_IN_URL = 'MTVE_Example'
    PLAYERS_PER_GROUP = 2
    NUM_ROUNDS = 1
    URL = 'meeting_url' #input meeting URL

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
        return dict(url = C.URL)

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
    window.onload = function(){ setTimeout( function(){ startCommunication(); },0); };

    function startCommunication() {
        var newWindow = window.open(js_vars.url, "_blank");
        setTimeout(() => {
            try {
                newWindow.close();
            } catch (error) {
                console.error("Unable to close the tab:", error);
            }
        }, 30000);
    }
</script>
{% next_button %}
{% endblock %}
```

***


### zTree
The videocommunication can be integrated into zTree by opening a browser tab using the external program function. The browser tab can be close the same way after a predefined time (i.e. a bit longer than the communication duration).