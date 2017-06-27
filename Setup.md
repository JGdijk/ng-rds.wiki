You define your models by creating a class and extend it from Model. Give it the properties this model will have e.g. id and name:

    import {Model} from "ng-rds";
 
    export class Task extends Model {
    
        public id: number;
    
        public name: string;
    }

Secondly you create a Model Config of the class made to configure the different orm options. You have to at least provide the made model:

    import {ModelConfig} from "ng-rds";
 
    export const TaskConfig: ModelConfig = {
        model: Task         // The class we just made
        primaryKey: 'id'    // optional
        relations: {}       // optional
    }

* **model**: the class that is extending on Model.
* **primaryKey**: the property of your model that is the primary key.
* **relations**: the relations with other models (see relations section).

To finish the setup add the ModelConfigs to the service:

    import {RdsService} from "ng-rds"; 
 
    export class AppComponent {
    
         constructor(private rdsService: RdsService) {
            rdsService.config([TaskConfig, ...]);
         }
    
    }

You are now ready to use your defined Models.