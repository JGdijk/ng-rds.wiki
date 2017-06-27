To **retrieve a relation** simply use the **join**() function and give the **model name** of the relation as **argument**.

    taskRds.join('Project').find(1)

The join() function also accepts an **array** of relations or **nested** relations chained by a dot.

    taskRds.join('Project.User').find(1)

It also accepts a **callback** function that accepts all **where**, **orderBy** and **join** functions.

    taskRds.join('Project', (callback: JoinCallback) => callback
        .where('id', '>', 2)
        .orderBy('name', 'ASC')
        .join('User'))
    .get()
    .subscribe((x: Task[]) => console.log(x)

