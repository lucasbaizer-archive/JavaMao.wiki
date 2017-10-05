# What are Events?
In MSL, Events are the root elements of each rule. Events are functions that are called when a particular action is performed. An MSL rule can _subcribe_ to Events in order to handle the Event.

There are currently 3 Events which can be subscribed to:
* CardPlaced
  This event is called when a player plays a card.
* CardPulled
  This event is called when a player pulls a card from the deck.
* CardGivenAsPenalty
  This event is called when a card is given to a player as a penalty for them breaking a rule.

# Syntax
Events are the root of an MSL rule, so they should look like this:

```
//start MSL script

//An example of subscribing to the CardPlaced event
Event::CardPlaced {
  //event handling code here...
}
```
