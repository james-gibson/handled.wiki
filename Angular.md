# Angular Cheatsheet

## Nx
### New Workspace
`npx create-nx-workspace`

### New App
`nx generate @nrwl/angular:app <name>`

### Routing Layer
`nx generate module app-routing --flat --module=app`

### New Library
`nx generate @nrwl/angular:library <name>`

### New Component
https://angular.io/cli/generate#component

`nx generate component --project=<projectName> <name>`
> Should ^ be a nrwl generator?

### New Service
`nx generate service <name>`

## Material UI
### Adding the library
```
nx add @angular/material
# Optionally
nx add @angular/cdk
```

### Schematics
https://material.angular.io/guide/schematics

`nx generate @angular/material:<schematicName> <componentName>`

Available Schematics:
- address-form	|  Component with a form group that uses Material Design form controls to prompt for a shipping address
- navigation	|  Creates a component with a responsive Material Design sidenav and a toolbar for showing the app name
- dashboard	|  Component with multiple Material Design cards and menus which are aligned in a grid layout
- table	        |  Generates a component with a Material Design data table that supports sorting and pagination
- tree	        |  Component that interactively visualizes a nested folder structure by using the <mat-tree> component
- drag-drop     |  Component that uses the @angular/cdk/drag-drop directives for creating an interactive to-do list

### Forms

#### Links
https://blog.logrocket.com/angular-formbuilder-reactive-form-validation/

#### General Gist
```
// imports
import { FormBuilder, FormControl, FormGroup, Validators } from '@angular/forms';

// Class properties
  name = new FormControl('', Validators.required);
  description = new FormControl('');
  assigneeId = new FormControl({ value: null, disabled: this.loading });
  completed = new FormControl(false);
  <formName> = this.fb.group({
    name: this.name,
    description: this.description,
    assigneeId: this.assigneeId,
    completed: this.completed,
});
...
// Injection
constructor(private fb: FormBuilder, ...) { ... }

onInit() {
  // Ensure form is clean
  this.<formName>.reset();

  // Pre-fill form where <formFieldName> is of type FormControl
  this.<formFieldName>.setValue('Some desired string')
}
```

#### Examples
##### Add text area input
```
// Class properties (assuming class has a formBuilder)
description = new FormControl('');
<formName> = this.fb.group({ // Note: this method might be deprecated...check this
   ...
   description: this.description,
   ...
 })

// Hydrating inside the class
this.description.setValue('A really interesting description');

// Reading from inside the class
console.log({description: this.description.value});

// Add to template
 <mat-form-field>
   <textarea matInput
    placeholder="Description"
    [formControl]="description">
   </textarea>
 </mat-form-field>
```

#### Validation


Show relevant error message at the form level
```
<mat-error *ngIf="!<formName>.valid">
  Whoops, you missed something.
</mat-error>
```

Show relevant error message at the field level (required)
```
<mat-error *ngIf="<formName>.controls['<fieldName>'].hasError('required')">
 <fieldName> is <strong>strongly</strong> suggested
</mat-error>
```

Disable HTML5 validation by adding `novalidate` to the form element (https://stackoverflow.com/questions/27541080/what-is-the-usage-of-angular-directive-novalidate-in-a-form-html-tag)

Disable submit button when form is invalid
```
// Add to submit button
[disabled]="!<formName>.valid"
```

