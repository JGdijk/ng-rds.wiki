To **attach** a relation you use the function **attach**():

_// at the moment only id's are accepted_

    taskRds.attach('Project', 1).to(1);
    taskRds.attach('Project', 1).to([1,2,3]);

    taskRds.attach('Project', 1, 1);
    taskRds.attach('Project', 1, [1,2,3]);

It is also possible to attach **directly** on a **retrieved model**:

    taskRds.find(1).subscribe(task => {
        this.task = task;
    })
 
    this.task.attach('Project', 1);

To **detach** a relation you use the function **detach**():

_// at the moment only id's are accepted_

    taskRds.detach('Project', 1).from(1);
    taskRds.detach('Project', 1).from([1,2,3]);
 
    taskRds.detach('Project', 1, 1);
    taskRds.detach('Project', 1, [1,2,3]);

With detaching you can also use a **wild card '*'** to **remove all** relations from a model e.g.

_// at the moment only available on the relation id's_

    projectRds.detach('Task', '*').from(1);

It is also possible to detach **directly** on a **retrieved model**:

    taskRds.find(1).subscribe(task => {
        this.task = task;
    })
 

    this.task.detach('Project', 1);