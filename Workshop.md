# Worklist Workshop

## Goals

* Create a paginated table that displays users' ID, first name, last name, email, and gender, and nationality
* Support sorting on the first name, last name, and email columns
* Support filtering by last name, gender (single-select with options 'any', 'male', and 'female'), and nationality (multi-select)
  * Filters should be "remembered" when the user refreshes the page
  * When there are no results for the criteria, the table should display a message and a button to clear the current filters
  * When there is an API fetch error, then the table should display a error message and a button to retry the API call with the current pagination/sorting/filters
* Allow users to be selected via row checkboxes and display the total number of selected users at the top of the page
* Display a hamburger menu on each row with a menu item to delete an individual user

## Getting Started

### Starting the API

This challenge comes with a very basic Node/Express.js API with data persisted in memory. The API can be started via `npm run start:api`. Once the API is started, you will see the message: `Example app listening at http://localhost:3000`.

The API has the following endpoints:

**GET /user**

* Returns sorted, paginated list of users based upon filter/sorting query parameters
* Query parameters: `genders` ('male' or 'female'), `nationalities`, `lastName`, `sortColumn` (email, firstName, or lastName), `order` ('asc' or 'desc'), `page`, `size`
* Example call: http://localhost:3000/user?genders=male&lastName=A&nationalities=NO,BR&sortColumn=email&order=asc&page=0&size=12

**GET /user/count**

* Returns count of sorted, paginated list of users based upon filter/sorting query parameters
* Query parameters: `genders` ('male' or 'female'), `nationalities`, `lastName`
* Example call: http://localhost:3000/user/count?genders=male&lastName=A

**GET /nationality**

* Returns list of nationality codes and names
* Example call: http://localhost:3000/nationality

**DELETE /user/:userId**

* Deletes a user by their ID
* Returns a 404 error when the userID is not found
* Example call: DELETE http://localhost:3000/user/

### Linking the Schematics project to the demo app

* CD into the `list-schematics` folder
  * Run `npm run build`
  * Run `npm run link:schematic`

### Install dependencies

* Run `npm i` in the demo-app folder

## Steps

### Step 1: Generate List Component

1. CD into demo-app
2. Run `ng g list-schematics:paginated-table` and provide the following options for the prompts:
   1. Directory: app/pages/user-worklist
   2. Name: user
   3. Selectable: Y
   4. Remembered: Y
   5. Hamburger menu: Y
3. Look through the newly created files in `demo-app/src/app/pages/user-worklist`
4. Add the UserFeatureModule to `imports` array in AppModule (`src/app/app.module.ts`)
5. Add `<app-user-table></app-user-table>` to `app/app.component.html`

**Checkpoint:** Run `npm run start` to see the current state of the form. When filters are specified and the page is refreshed, the previous filter values are "remembered". The list also supports selection with select all.

### Step 2: Generate Nationality Store

1. Create an API service for the nationality resource GET endpoint
   1. In the `app/api-models` folder, create a `NationalityDTO` model and export it from the index file
   2. In the `app/api-services` folder, create a `NationalityHttpService` with a `getNationalities` method that calls the nationality GET endpoint via the `HttpClient`. Decorate the service class with `Injectable({ providedIn: 'root' })`.
2. Run `ng g list-schematics:loadable-entity` and provide the following options for the prompts:
   1. Directory: app/data-stores/nationality
   2. Name: nationality
   3. Pagination?: N
   4. Query params?: N
   5. Get?: Y
   6. Delete by Key?: N
3. Go to `app/data-stores/nationality/nationality.entity`  and define your state entity with its ID and name

**Checkpoint:** Go through the other files in the `app/data-stores/nationality` folder. The schematics that you ran in the second step generated an entity NgRx store and facade for you with additional properties to track the statuses of performed CRUD actions. `@app/data-stores/loadable-entity`  provides an additional interface above the NgRx entity store library along with helper methods/services to easily generate actions, reducers, effects, and facades to interact with the entity store.

### Step 3: Populate the Nationality select filter

*Recommended Reading:*

https://angular.io/guide/reactive-forms#grouping-form-controls

https://material.angular.io/components/select/overview

1. Go to `app/data-stores/nationality/nationality-entity.service.ts` and implement the `loadAll` method from the `ILoadableEntityService` interface in `NationalityEntityService` 
   1. Create a nationality DTO model and `NationalityHttpService` in `api-models` and `api-services`. The Entity service should call `NationalityHttpService` to get its data.
2. Add `NationalityEntityStateModule` from `@app/data-stores/nationality` into the `imports` array in `UserFeatureModule` created in the beginning
3. Update the constructor services in `UserTableComponent` 
   1. Replace `someDataFacade: MockEntityFacade` with `nationalityFacade: NationalityFacade` . Note: this is easiest if you first right click > rename the property and then change the type afterwards.
      1.  Import `NationalityFacade` from `@app/data-stores/nationality`
      2.  Change the name of `someData$` to `nationalities$` and update the `mat-select` in the HTML to pull data from `nationalities$` instead of `someData$`
      3.  Rename searchForm's  `someData` property (and its interface, `ISearchForm`) to `nationalities` and update the `formControlName` in the HTML from `someData` to `nationalities`
4. Update the filter preferences interface the `setPreferredFilters` and `monitorAndSaveFilterPreferences` method as necessary to account for form group changes

**Checkpoint: **Run `npm run start` and notice that the list component waits for the nationalities to load before displaying list data. When you make selections and refresh the page, then the previously selected nationalities should be re-selected upon load.

### Step 4: Generate User store

*Recommended Reading*

https://www.learnrxjs.io/learn-rxjs/operators/combination/forkjoin

1. Create a user DTO and query parameters DTO model in `api-models`. The API DTO includes many properties, but it is only necessary to include properties that will eventually be needed by the table for this challenge.
2. Create a user API service in `api-services` with methods for the user resource get, count, and delete by key endpoints
3. Run `ng g list-schematics:loadable-entity` and provide the following options for the prompts:
   1. Directory: app/data-stores/user
   2. Name: user
   3. Pagination?: Y
   4. Query params?: Y
   5. Get?: Y
   6. Delete by Key?: Y
4. Go to `app/data-stores/user/user.entity`  and define `IUserEntity` and `IUserQueryCriteria` with any required properties 
   1. For `IUserEntity`, consider the columns you'll eventually put in your table
   2. For `IUserQueryCriteria`, consider the query params accepted by the API
      1. You do not need to include page parameters in this model. Paging is handled by a separate property in the actions created for `user.actions`.

### Step 5: Display table data

1. Go to `app/data-stores/user/user-entity.service.ts` and implement the `loadPage`, `deleteByKey` methods from the `ILoadableEntityService` interface in `UserEntityService` 
   1. **Tip:** the `loadPage` method requires return type includes both the total entity count along with the paged entities. However, the API supplies the entities and count via separate API calls. Consider using the `forkJoin` operator to get both the entities and count when they return from the API. 
2. Add `UserEntityStateModule` from `@app/data-stores/user` into the `imports` array in `UserFeatureModule` 
3. Replace `tableDataFacade: MockEntityFacade` with `tableDataFacade: UserFacade`
4. Update the `IUserTableRow` interface to contain properties needed to display each table row according to the requirements section
5. In the HTML, add column definitions (the ng-containers with the `matColumnDef` attributes) for each of the properties in `IUserTableRow`. Only include the `mat-sort-header` attribute on columns intended to be sortable (email, first/last name).
6. In the component, update `displayedColumns` to include all of the column definition names
7. Update the map pipe in the `entities$` observable and map the entities list from `IUserEntity` to `IUserTableRow`

**Checkpoint:** Start the application and you can now page through a list of people. However, the nationality column just displays the nation's code instead of the full country name.

### Step 6: Display nationality name in table

*Recommended Reading*

https://www.learnrxjs.io/learn-rxjs/operators/combination/combinelatest

https://www.learnrxjs.io/learn-rxjs/operators/combination/withlatestfrom

1. Update the `entities$` stream so that each `IUserRow` row is mapped using both the nationalityFacade's and userFacade's entities streams.
   1. This could be accomplished through either the `combineLatest` or `withLatestFrom` rxjs operators

### Step 7: Filter/sort table data

1. Create a "gender" single-select in the HTML with hard-coded `mat-option` tags 

   1. Rename the `otherData` property of `searchForm` to `gender`. 
   2. In the HTML, assign the single-select to formControlName="gender"
   3. Remove `otherDataFacade: MockEntityFacade` from the constructor and all references to it in the component and template file
2. Create a "lastName" form input 
   1. Rename the `anotherData` property of `searchForm` to `lastName` and update the component and HTML as needed
3. Update the `setPreferredFilters` and `monitorAndSaveFilterPreferences` methods as necessary to account for form group changes
4. Update the `ngAfterViewInit` method and map the sort and searchForm.valueChanges observables to  `Partial<IUserQueryCriteria>`
5. Remove `otherDataFacade` and all references to it in the component and template

### Step 8: Implement Delete menu row option

1. In the component, rename the `sayHi` method to `deleteUser`
2. In the HTML, find the menu item that calls the old `sayHi` method and replace it with `deleteUser`

### Step 9: Additional features

1. Update the user effects so that an error toast pops up when the delete API call fails
2. Display the number of selected users at the top of the table list

## Troubleshooting

### Chrome Dev Console

#### NullInjectorError

**Error Message**

```
NullInjectorError: R3InjectorError(AppModule)[PersonFilterPreferenceMockService -> PersonFilterPreferenceMockService -> PersonFilterPreferenceMockService]: 
  NullInjectorError: No provider for PersonFilterPreferenceMockService!
```

**Solution**

If the service is intended to be a singleton (only one instance of it in the app), then ensure that the service class has the `@Injectable({ providedIn: 'root' })` decorator; otherwise, ensure that the service class has the `@Injectable()` decorator and is provided at the module or component level for your consuming component/service.

#### Invalid Mat-Table displayed column name

**Error Message**

```
Error: Could not find column with id "XYZ".
```

**Solution**

Check the array of names you are providing to your table's `*matHeaderRowDef` input and ensure they all align with some `matColumnDef` attributes that you've set.



### Command Line Errors

#### Ivy Library Message

**Error Message**

```
error NG6002: Appears in the NgModule.imports of AppModule, but itself has errors
"This likely means that the library (@angular/material/menu) which declares MatMenuModule has not been processed correctly by ngcc, or is not compatible with Angular Ivy. Check if a newer version of the library is available, and update if so. Also consider checking with the library's authors to see if the library is expected to be compatible with Ivy."

```

**Solution**

Quit the build (Ctrl + C) and re-run via `npm run start` and then the newly added modules will be compiled.