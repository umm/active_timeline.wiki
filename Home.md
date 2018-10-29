[ **English** | [Japanese](Home.ja.md) ]

# About ActiveTimeline

![Screenshot](https://user-images.githubusercontent.com/838945/47638855-244d5480-dba3-11e8-9122-919f22b53fb8.png)

It is a live to add Roger processing to the timeline.

Originally, it becomes possible to incorporate functions such as time jumping based on the royal condition without requiring coding for the timeline, which is only a function of making the time axis one way.

# Predicate, Behaviour and Condition

The ActiveTimeline has three important concepts: Predicate, Behavior and Condition.

By constructing a Timeline by appropriately combining these, it becomes possible to build logic without coding.

## Predicate

It is **predicate** to decide details of Behavior which will be described later.

Information such as "What conditions are met and where?" And "(In case of Behavior with transition) What is the destination?"

### Parameters

* **Condition**
    * Conditions for invoking Behavior
    * Specify Condition Component (described later)
* **Check Every Frame**
    * Whether to check Condition every frame
    * If it is not checked, make a judgment at the last frame of the Behavior Clip
* **Type**
    * Set for Behavior with transition
    * The following 6 types are prepared
        * Time
        * Frame
        * First
        * Last
        * Clip
        * PlayableDirector
* **(Value)**
    * Parameter according to Type
    * In case of Time, Frame, Clip, PlayableDirector, set corresponding values respectively

## Behaviour

It is expressed as a Clip to be placed on the Timeline's Track. This is an entity **"What can be done"**.

You can freely manipulate the one-way time axis such as "Jump to another clip" or "Loop within the clip's time".

Currently available Behavior is as follows.

* JumpBehaviour
* LoopBehaviour
* WaitBehaviour
* SwitchBehaviour
* LabelBehaviour

### JumpBehaviour

Jump to the position indicated by Predicate.

If Predicate's Condition is not met, we will pass without jumping.

### LoopBehaviour

Continue to loop through the clip until Predicate is satisfied.

If Condition is not given to prevent infinite loop, we will pass straight through.

### WaitBehaviour

Stop Timeline time until Predicate is satisfied.

If Condition is not given in order to prevent infinite stop, we will pass straight through.

### SwitchBehaviour

It jumps to the position of the first satisfied among the plural Predicate.

If neither Predicate is set nor any Predicate is satisfied, we will pass.

If more than one Predicate is filled with the same frame, take precedence over the list.

In addition, due to the specification of Exposed Reference used in Condition etc., there is a possibility that the copied lines will be the same instance, so in that case you need to set it again after doing `Unexpose Property`.

![Unexpose Property](https://user-images.githubusercontent.com/838945/47638371-b6545d80-dba1-11e8-9b96-3aa79c14b774.png)

### LabelBehaviour

This is a label to specify as a jump destination when Clip is specified for Type of Predicate.

This Behavior itself does not have any function.

## Condition

It is **condition** to set to Predicate.

Various conditions such as slightly complicated logic operation and input event are prepared.

Some Condition can specify different Condition, and by combining it it is possible to construct logic such as "fire when the button is clicked three times".

Currently prepared Conditions are as follows.

* Logical operation
    * And
    * Or
* Primitive values
    * Bool
    * Int
    * Float
    * String
* User input events
    * PointerClick
    * PointerDown
    * PointerUp
    * PointerEnter
    * PointerExit
    * BeginDrag
    * EndDrag
    * Drag
    * Drop
* Others
    * Timer
    * Counter

### And, Or

It ignites when two Conditions are satisfied.

And is when both are satisfied, Or when either is satisfied.

### Bool, Int, Float, String

It ignites when Actual's value matches Expected.

Basically change the value from script.

### User input events

It fires when an event corresponding to some `UIBehaviour` attached to a GameObject to which Condition is set occurs.

### Timer

It ignites when the threshold seconds have elapsed from the Clip start time.

It is possible to select whether to reset at the start of Clip.

### Counter

When the condition set in Condition is ignited a threshold number of times it ignites.

It is possible to select whether to reset at the start of Clip.
