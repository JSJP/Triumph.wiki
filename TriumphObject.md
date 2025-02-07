This is the fundamental class for all the classes in Triumph projects. This class will handle the following functions.

1. The global Log Object.
<br>A global Log Object, instance of LogRouter will be created and handle all the Log Requests of the whole Application.

2. TriumphObjectState, which is used to store the state of the Object.
<br>It will have States, which is a Key/Value pair.
<br>And SubStates, which is a Key/State Object pair.

3. Object Name.
<br>Convention: Default name: TriumphObject, the final name will be <Input Object Name> + "-Triumph Object".