If you would like to couple models together we can configure the relation in the setup.

lets say we would like to have a setup where a project can have multiple tasks:

    import {ModelConfig} from "ng2-orm";
 
    export const ProjectConfig: ModelConfig = {
        model: Project,
        primaryKey: 'id',
        relations: {
            tasks: {type: 'hasMany', model: Task, relationId: 'task_ids'}
        }
    }
 
    export const TaskConfig: ModelConfig = {
        model: Task,
        primaryKey: 'id',
        relations: {
            project: {type: 'belongsTo', model: Project}
        }
    }

the following options are available (more comming):

* **type**: At the moment either a _hasMany_ or _belongsTo_ relation
* **model**: The relations model
* **relationId**: _See below_

The **key** of the configuration _(tasks / project)_ will describe how the **relation is found** in the object when adding or retrieving the model e.g.

    // has an array of tasks because of the hasMany relation
    let project = {
        id: 1,
        name: project1,
        tasks: [
            {id: 1, name: task1}
        ]
    };
 
    // has a single project because of the belongsTo relation
    let task = {
        id: 1,
        name: task1,
        project: {id: 1, name: project1}
    };

The **relationId** will contain only the **id(s) of a relation** when adding a model.

By **default** the relationId will be set to model_id for a single relation (e.g. belongsTo) or model_ids for a relation with multiple connections (e.g. hasMany).

    // has an array of ids because of the hasMany relation
    let project = {
        id: 1,
        name: project1,
        task_ids: [1,2,3]
    };
 
    // has a single id because of the belongsTo relation
    let task = {
        id: 1,
        name: task1,
        project_id: 1
    };

The final thing you want to do is adding the relation as a **public property to your model**:

Task:

    public project: Project;

Project:

    public tasks: Task[];