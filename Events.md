# What are Events?
In MSL, Events are the root elements of each rule. Events are functions that are called when a particular action is performed. An MSL rule can _subcribe_ to Events in order to handle the Event.

There are currently 3 Events which can be subscribed to:
* `CardPlaced`:
  This event is called when a player plays a card.
* `CardPulled`:
  This event is called when a player pulls a card from the deck.
* `CardGivenAsPenalty`:
  This event is called when a card is given to a player as a penalty for them breaking a rule.

MSL allows multiple events to be subscribed to in a single MSL rule file.

# Syntax
Events are the root of an MSL rule, so they should look like this:

```
//start of MSL script

//An example of subscribing to the CardPlaced event
Event::CardPlaced {
  //event handling code here...
}

//also subscribing to the CardPulled event
Event::CardPulled {
  //some other event handling code here...
}

//end of MSL script
```

# Interpreting Events
At compile-time, a reference to each event in the rule are created and stored. At runtime, when an action is performed in the game which can be handled by an MSL event, each subscription to that event is called.