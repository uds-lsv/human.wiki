
<!-- 
In order to let HUMAN know which tasks to show to annotators in which order, you need to define an Annotation Protocol (AP). This is a JSON-style file that is written using a specific AP syntax. In this tutorial, you will learn how to write your own AP.

# Getting started

Create an empty text file, that we will now call `protocol.json`. As it is a JSON object, all its future content will be embedded in one set of curly braces `{}`. Inside these braces, you can define states and questions that will be shown to the annotators.

The first state that **all** APs must include, is the `start` state. It is necessary for the internal state-machine to know where to begin. It also loads new data from the data base. Let's define it:

```
"start": {
    "type": "loading",
    "transitions": [["onDone", "s0"]]
}
```

* `start` is the name of this state
* `type` is the type of state this is. There are several types of states. While most define different annotation states, some are used for for technical actions such as loading data or error handling. The type of this state is `loading`, which loads a new instance to annotate from the data base. More on state types [here](https://github.com/uds-lsv/human/wiki/State-Types).
* `"transitions"` defines to which state to move next, given a certain action. For the loading-type state, the only action that is performed is `"onDone"` (meaning, the data has been loaded), and once this action is performed, we will transition to state `s0`, which we have not yet defined. In other words, `onDone` is the transition _path_ that leads to _target_ state `s0`. More on transitions [here](https://github.com/uds-lsv/human/wiki/Actions-and-Transitions).

So far, we have defined in our AP that it should load data from the database and then move to state `"s0"`. We now want let our annotators perform an annotation task based on the loaded data, so we need to define state `s0"` and any other subsequent annotation-states. Proceed [here](https://github.com/uds-lsv/human/wiki/State-Types) to learn more about states and the types available.
 -->



## In short

The protocol is composed of states.

State syntax:
```yml
<state-name>:
    type: <task-type>
    transitions:
        - <trigger1>:
              target: <target1-state-name>
        - <trigger2>:
              target: <target2-state-name>
    <option-key>: <option>
```
Components:
* state-name\
The identifier for the state.
When running `flask init-db` or `flask reset-annotations`, for all state names except 'start' a column is created to save the annotations in.
* task-type\
The name of the task type. Refer to [Task-Types](./Task-Types) for a list and documentation of all possible task types.
* transitions
When a state has options, we need to define the target-state for each one. For example, if the annotator chooses the `trigger1` option HUMAN will transition into the state target1-state-name. If the annotator, however, chooses the `trigger2` option, the target-state is `target2-state-name`.
    * trigger\
    The name of the transition: E.g. "YES" or "NO" for boolean task type. "*" is the wildcard transition name and will always transition to its target.
    * target-state-name\
    The name of the state that should be transitioned into when triggered.
* options\
Options for the task type. Refer to [Task-Types](./Task-Types) for the possible options for each task.

### Requirements:
* A start state that loads a datatype from the server
* A transition with target 'end' to save annotations
* No duplicate states
* No state named 'end'
* For further requirements of a specific task-type refer to its documentation.
