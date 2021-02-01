# Strategies to Improve Angular Productivity

## Blockers

Some of the main difficulties that novice angular developers experience in the P+ codebase include:

* Creating and managing NgRx state, specifically:
  * Designing state interfaces
  * Understanding and efficiently scaffolding boilerplate NgRx code
* Asynchronous programming with rxjs
* Implementing new product requirements in reused code

A POC was created to demonstrate methods to reduce the complexity of our codebase through component and service composition, standardized NgRx state and service interfaces, and code generation schematics: https://github.com/gabrielleriley/worklists-poc/tree/workshop

## Solutions

### Standardize NgRx usage via Entity State and Schematics

Many features simply use NgRx as a middle-man to call their API service, so some developers do not understand why they should bother writing extra code. However, NgRx can be a useful tool to monitor resource CRUD action state and enforce resource business workflows through reducers and effects (ex: when an appointment is scheduled, then send notifications to participants).

The `@ngrx/entity` library provides an entity state interface and helper functions to reduce the complexity involved in maintaining a list of resources. The POC extended the NgRx entity state in order to create the "loadable entity" library to provide interfaces and helper functions to:

* Monitor the state (loading, completed, failed) of CRUD actions performed for a API resource
* Manage the resource collection's current pagination and query criteria through partial criteria updates
* Create actions, reducers, effects with minimal code while still providing full control to the developer
* Generate a fully implemented and customizable facade with a standard interface

The loadable-interface library, combined with its corresponding schematics, greatly reduces the burden of planning and writing a feature's resource state management.

### Compose reusable components and tools

Without UX and product management buy-in for a library of black-box components, new feature epics will continue to force teams to make updates to complex, widely reused components. Each update to these shared components increases their complexity and introduces a risk of breaking existing features. These problems can be avoided by breaking down reusable logic and components into small, composable pieces. Through composition, we can implement new functionality in an additive way without changing existing code. 

Some prime targets for reusability include:

* Enforcing basic user interaction and styling patterns
* Reducing redundant code (ex: table row selection, select-all multiselects, common pipe functions)

#### Composable Components for UX and Styling

The POC app recreated the paginated card-list (`nx-list`) pattern with composable components containing minimal logic. Via these components, styling and basic user interaction patterns were applied depending upon the table data state. This composable design gives the development team direct access to their form group and material component APIs, which enables the team to easily implement new functionality as required by business needs. Additionally, by providing developers with direct access to their form controls, we can align our frontend code with examples widely found in online Angular guides and documentation and reduce the prerequisite rxjs knowledge required to be productive in the frontend codebase.

#### Single Responsibility Services for Common Functionality

In the POC app, persistent table selection logic was implemented as a reusable class: `PersistedTableSelections`. This class kept track of selections across all pages and implemented select-all page functionality. In order to use this class, the developer just needed to initialize the class, provide the class with new entity IDs as they fetched, and bind their template checkboxes to the class's properties. Examples of this class's usage are provided in the appendix.

### Angular Schematics

Through schematics, we can provide templates for common design patterns using best-practices.

#### NgRx Schematics

The POC included a basic schematic to scaffold all of the NgRx boilerplate code. Once the schematic is run, the developer simply needs to define their entity interface and implement a service to call relevant API endpoints and map the DTO to their entity.

#### Component Schematics

The POC included a schematic to generate a custom paginated card-list component that could include row selection, row actions, and "remembered" filter settings depending upon a few prompts. 

### Improve Onboarding for New Developers

All developers without Angular experience should complete the Tour of Heroes tutorial during their onboarding process. Additionally, similar to the `workshop` branch of the POC, we can create an additional onboarding exercise to guide new developers through using common Angular Material components, composing view model data via basic rxjs operators for the async pipe, and unit testing components and services. 

## Implementation Challenges

### Reduce UX Variation

Increased developer freedom introduces the potential for increased UX variation across the app. In order to reduce these variations, we should collaborate with the UX team to create a list of applicable AC for each common page design pattern and a corresponding code review checklist. These shared AC can be attached to relevant stories via Jira Templates so that POs and QAs can enforce these basic UX standards.

### Developer Education

In order to discourage inappropriate changes to established reusable components and services, we should educate developers on strategies to create composable single-responsibility components through wiki guides, code comments, and our onboarding process, and we should monitor code changes to reused components on a regular basis. When unsuitable changes are made to an existing component, then the new inputs and methods can be marked as deprecated and a tech debt story should be created to refactor out the new logic. If the new logic is applicable to multiple features, then the new logic can be refactored into a new reusable service or component; otherwise, it can be relocated back to its feature's component. Since existing reusable components should begin with minimal logic, all tech debt refactors should be trivial.

## Appendix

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