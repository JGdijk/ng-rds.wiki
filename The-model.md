The retrieved models contain the following functions:

* **save**() will add or save the model

* **update**(data) will update the model 

    data {name: 'new_task_name', ...}

* **remove**() will remove the model

* **attach**() _see the relations section_

* **detach**() _see the relations section_

e.g.

    taskRds.find(1).subscribe(task => {
        this.task = task;
    })
 
    let data = {name: 'new_task_name'};
    this.task.update(data);

Every model has a **modelStamp** property attached to it with the following properties:
* **init**: boolean
* **added**: boolean
* **updated**: boolean
* **relationUpdated**: boolean
* **timestamp**: number

The modelStamp will give you information about the action happend to the object. Note that the action only tells you what happend to the object according to the resulting array, it doesn't tell you what action made this happen. e.g.
both the following situations will flag the objects modelStamp as added:
* an object gets added because it simply was added to the rds by the add() function
* an object gets added because after an update it now passes a where check.

ModelStamps help you in creating specific animations on different actions.

**Important**

**make sure that you use angulars _changeDetection: ChangeDetectionStrategy.OnPush_ and _trackBy on ngFor_ so that components will not be recreated unnecessarily!**

