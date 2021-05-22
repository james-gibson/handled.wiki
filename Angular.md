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

