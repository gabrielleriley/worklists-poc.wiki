# Strategies to Improve Angular Productivity

## Blockers

Some of the main difficulties that developers experience in the P+ Angular codebase include:

* Implementing new product requirements in reused code
* Asynchronous programming with rxjs
* Creating and managing NgRx state, specifically:
  * Designing state interfaces
  * Understanding and efficiently scaffolding boilerplate NgRx code

A POC was created to demonstrate methods to reduce the complexity of our codebase through component and service composition, standardized NgRx state and service interfaces, and code generation schematics. 

A tutorial to use the schematics and components was created at: https://github.com/gabrielleriley/worklists-poc/wiki/Workshop

Branch with completed tutorial: https://github.com/gabrielleriley/worklists-poc/tree/workshop

## Solutions

### 1. Compose reusable components and tools

Without UX and product management buy-in for a library of workflow components, new feature epics will continue to force teams to make updates to complex, widely reused components. Each update to these shared components increases their complexity and introduces a risk of breaking existing features. These problems can be avoided by breaking down reusable logic and components into small, composable pieces. Through composition, we can implement new functionality in an additive way without changing existing code. 

Some prime targets for reusability include:

* Enforcing basic user interaction and styling patterns
* Reducing redundant code (ex: table row selection, select-all multiselects, common pipe functions)

#### Composable Components for UX and Styling

The POC app recreated the paginated card-list (`nx-list`) pattern with composable components containing minimal logic. These components existed in the feature's template alongside Angular Material components (filters, table, paginator) to enforce styling and user interaction patterns. This method of component composition gives development teams direct access to their form group and Angular Material component APIs, which can improve Angular development efficiency by:

* Improving the utility of online Angular documentation, tutorials, and code examples
* Reducing the amount of template and form setup code in the component

* Simplifying the process of implementing new functionality as required by business needs

#### Single Responsibility Services for Common Functionality

There are many opportunities to encapsulate commonly used, simple component-management functionality in small classes or services to reduce redundant code. Table selection logic was implemented as a reusable class: `PersistedTableSelections`. This class kept track of selections across all pages and implemented select-all page functionality. In order to use this class, the developer just needed to initialize the class, provide the class with new entity IDs as they fetched, and bind their template checkboxes to the class's properties. 

### 2. Standardize NgRx usage via Entity State and Schematics

Most pages in P+ contain simple, independent features that do not interact with other states in the global store. Consequently, some teams do not understand the benefit of NgRx over directly calling their APIs. However, NgRx can still be a useful tool for isolated features to monitor resource CRUD action state and enforce some basic data workflows (ex: when an item is updated, then refetch all items).

The `@ngrx/entity` library provides an entity state interface and helper functions to reduce the complexity involved in maintaining a list of resources. The POC extended the NgRx entity state in order to create the "loadable entity" library to provide interfaces and helper functions to:

* Monitor the state (loading, completed, failed) of CRUD actions performed for a API resource
* Manage the resource collection's current pagination and query criteria through partial criteria updates
* Create actions, reducers, effects with minimal code while still providing full control to the developer
* Generate a fully implemented and customizable facade with a standard interface

The loadable-interface library, combined with its corresponding schematics, greatly reduces the burden of planning and writing a feature's resource state management.

### 3. Angular Schematics

Through schematics, we can provide templates for common design patterns using best-practices.

The POC included two basic schematics: an entity NgRx schematic and a paginated card-list component. The NgRx schematic generated all boilerplate code for an entity store and only required the developer to define their entity interface and implement a service to map their API service calls to their entity. The paginated list component generated a custom paginated card-list component that could include row selection, row actions, and "remembered" filter settings depending upon a few prompts.

## Implementation Effort

### Composable Components and Schematics

The composable components and component schematic can be utilized in the application with minimal effort after renaming the components and updating the schematic.

### NgRx "Loadable Entity" Store

Feature teams can begin immediately expanding their usage of the NgRx library and implement the Loadable Entity interface in their entity stores. Helper methods and services can be moved into the app after unit tests and minor refactors have been completed.

## Implementation Challenges

### Reduce UX Variation

Increased developer freedom introduces the potential for increased UX variation across the app. In order to reduce these variations, we should collaborate with the UX team to create a list of applicable AC for each common page design pattern and a corresponding code review checklist. These shared AC can be attached to relevant stories via Jira Templates so that POs and QAs can enforce these basic UX standards.

### Developer Education

In order to discourage unsuitable changes to established reusable components and services, we should educate developers on strategies to create composable single-responsibility components through wiki guides, code documentation comments, and our onboarding process. Additionally, we can monitor code changes to reused components on a regular basis. When unsuitable changes are made to an existing component, then the new inputs and methods can be marked as deprecated and a tech debt story should be created to refactor out the new logic. If the new logic is applicable to multiple features, then the new logic can be refactored into a new reusable service or component; otherwise, it can be relocated back to its feature's component. Since existing reusable components should begin with minimal logic, all tech debt refactors should be trivial.

## Code Examples

### Example Card-List Template

In the POC, card-list components are composed with the following pattern:

```HTML
<app-card-list [isLoading]="isLoading$ | async" [isPreloading]="isPreloading$ | async"
    [hasError]="displayTableError$ | async" [isEmpty]="isEmptyList$ | async">
    <app-card-list-fab-action-section>
        <button mat-fab color="primary">
            <mat-icon>add</mat-icon>
        </button>
    </app-card-list-fab-action-section>

    <app-card-list-preloading-indicator></app-card-list-preloading-indicator>
    <app-card-list-loading-indicator></app-card-list-loading-indicator>

    <app-card-list-filters-section [formGroup]="searchForm">
		<!-- Form fields -->
    </app-card-list-filters-section>
    <app-card-list-table-section>
        <table mat-table matSort [dataSource]="entities$ | async">
			<!-- Table Contents -->
        </table>
    </app-card-list-table-section>
    <app-card-list-empty-message>No people found<button (click)="clearFilters()" mat-raised-button color="primary">Clear
            Filters</button>
    </app-card-list-empty-message>
    <app-card-list-error-message>
        <mat-icon>warning</mat-icon>Failed to load people
        <button (click)="retry()" mat-raised-button color="primary">Retry</button>
    </app-card-list-error-message>
    <mat-paginator [pageSize]="pageSize" [length]="totalEntitiesCount$ | async"></mat-paginator>
</app-card-list>
```

### Table Selection Helper

#### Component Logic

```typescript
	public tableForm = new PersistedTableSelections();
	// Inform the class when entities are displayed on the table
	public entities$: Observable<IUserTableRow[]> = this.tableDataFacade.entities$.pipe(
        tap((entities) => {
            const ids = entities.map((e) => e.id);
            this.tableForm.addControlsForIds(ids);
        }));

	// Remove IDs when the resource is deleted
    public deleteUser(id) {
        this.tableDataFacade.deleteByKey(id);
        this.tableForm.removeControlsForIds([id]);
    }
```



#### Template Bindings

```html
        <ng-container matColumnDef="select">
            <th mat-header-cell *matHeaderCellDef>
                <mat-checkbox color="primary" (change)="tableForm.togglePage($event)"
                    [checked]="tableForm.allChecked | async" [indeterminate]="tableForm.indeterminate | async">
                </mat-checkbox>
            </th>
            <td mat-cell *matCellDef="let row">
                <mat-checkbox color="primary" [formControl]="tableForm.getRowControl(row.id)">
                </mat-checkbox>
            </td>
        </ng-container>
```

### Loadable Entity State Interfaces

```typescript
export enum LoadableAction {
    Create = 'Create - Loadable Entity',
    ReadAll = 'Read All - Loadable Entity',
    ReadPage = 'Read Page - Loadable Entity',
    Update = 'Update - Loadable Entity',
    Patch = 'Patch - Loadable Entity',
    DeleteEntity = 'Delete by Entity - Loadable Entity',
    DeleteByKey = 'Delete by Key - Loadable Entity',
    CustomAction = 'Custom Action - Loadable Entity',
}

export interface ILoadableActionTimestamp<CustomActionTypeEnum = {}> {
    loadableActionType: LoadableAction,
    timestamp: Date,
    identity?: string | number;
    nonCrudActionTypeName?: CustomActionTypeEnum; // Intended for tracking extraneous "action" HTTP endpoints (ex: send, publish, etc)
}

export interface ILoadablePageInfo {
    pageIndex: number;
    pageSize: number;
}

interface ILoadableEntityProperties<Criteria = {}> {
    totalEntitiesCount: number;
    inProgressActions: ILoadableActionTimestamp[];
    completedActions: ILoadableActionTimestamp[];
    failedActions: ILoadableActionErrorTimestamp[];
    criteria: Criteria;
}

export interface ILoadableEntityPageProperties<Criteria = {}> extends ILoadableEntityProperties<Criteria> {
    currentPage: ILoadablePageInfo;
}
```

