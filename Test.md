# Automation Advanced JSON Editor

Here we will walk through the steps required to hook up a simple trigger to an existing assessment, using the advanced JSON editor provided in the ACT.md automation library.  Though the example given is contrived, it represents the real process which the ACT.md engineering team currently uses to add a custom trigger to a pre-existing assessment or template within ACT.md.  

### Step 1: Create the assessment with the correct permissions using the standard workflow editor UI.

The setup of the assessment, group permissions, questions, and answer options typically takes place before involving the engineers.

<img width="889" alt="screen shot 2018-07-23 at 12 58 10 am" src="https://user-images.githubusercontent.com/4008333/43058091-b6f68c58-8e13-11e8-8f1b-846a160b4581.png">

For the sake of this example, we will create a very simple assessment with one radio question.

![image](https://user-images.githubusercontent.com/4008333/43058228-89bf098a-8e14-11e8-9218-35c9df8c7cf4.png)

The assessment will have one trigger.  When question answer is Blue and the assessment is finished, it will trigger another assessment to be assigned: the "Favorite food assessment"

### Step 2: Choose the template/assessment/action that will be run when the trigger is fired.

Find the template in the library and click the "Advanced Edit" button  

![image](https://user-images.githubusercontent.com/4008333/43058489-e9aebfce-8e15-11e8-875e-57f48b98fa34.png)

Find the assessment id in the first line of JSON:  

<img width="583" alt="screen shot 2018-07-23 at 1 16 11 am" src="https://user-images.githubusercontent.com/4008333/43058517-0cc13cc6-8e16-11e8-8d2f-6a0490e2e25a.png">

### Step 3: Create register block for assessment object.  

This JSON snippet goes inside the createassessment action, which has the slug "favorite-color-assessment".  This tells the automation engine to create a reference to the assessment object as identified by a unique slug, which can be used to attach triggers to it.  The slug we typically give to the reference object is the action slug plus the postfix "-reference".  For the createassessment action in this example, the reference slug is "favorite-color-assessment-reference".

```
"register": [{
  "slug": "favorite-color-assessment-reference",
  "service": "ACTMD",
  "object_id": "[[ref:favorite-color-assessment]::output['object_id']]",
  "object_type": "[[ref:favorite-color-assessment]::output['object_type']]",
  "object_updated_at": "[[ref:favorite-color-assessment]::output['object_updated_at']]"
}]
```

### Step 4:  Create register block for question object.  

This JSON snippet goes inside the createquestion action, which is identified by the slug "what-is-your-favorite-color".  This tells the automation engine to create a reference to the question object as identified by a unique slug, which can be used to attach triggers to it.  The slug we typically give to the reference object is the action slug plus the postfix "-reference".  For the createquestion action in this example, the reference slug is "what-is-your-favorite-color-reference".

```
"register": [{
  "slug": "what-is-your-favorite-color-reference",
  "service": "ACTMD",
  "object_id": "[[ref:what-is-your-favorite-color]::output['object_id']]",
  "object_type": "[[ref:what-is-your-favorite-color]::output['object_type']]",
  "object_updated_at": "[[ref:what-is-your-favorite-color]::output['object_updated_at']]"
}]
```

### Step 5:  Add trigger_templates in createquestion action to register trigger on question and assessment references.

```
 "trigger_templates": [
     {
       "actions": [
         {
           "action_id": "a21272f7-44e3-4714-9fa3-e1ed2ffe5c9e",
           "action_type": "WorkflowTemplate"
         }
       ],
       "conditions": [
         {
           "condition": {
             "op": "=",
             "attr": "answer_value",
             "val_type": "string",
             "val_right": "Blue"
           },
           "conditionable": "[[ref:what-is-your-favorite-color-reference]]"
         },
         {
           "condition": {
             "op": "=",
             "attr": "progress",
             "val_type": "string",
             "val_right": "finished"
           },
           "conditionable": "[[ref:favorite-color-assessment-reference]]",
         }
       ]
     }
 ]
```




