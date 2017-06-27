To **add** items use the **add()** function:

    taskRds.add([
        {id: 1 , name: 'task1'},
        {id: 2 , name: 'task2'}
    ]);

_*you can also add a singel item by inserting a single object instead of an array._

To **update** items use the **update()** function:

    taskRds.update({name: 'all the same'}); //gives all the tasks the same name

_*see the statement section how to select which items to update._

To remove items use the remove() function:

    taskRds.remove(); // removes all the tasks

_*see the statement section how to select which items to update._