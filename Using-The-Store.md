# Docs
* [NgRx Intro](https://medium.com/frontend-fun/angular-ngrx-a-clean-and-clear-introduction-4ed61c89c1fc)
* [NgRx Selectors](https://ngrx.io/guide/store/selectors)

![](https://pbs.twimg.com/media/DNU_mOQWsAAn0U6.jpg:large)
# Getting data from the store

## State
```
export interface FiltersState {
  dateRange: DateRangeState;
  ...more properties
}
```
[Example state](https://github.com/asfadmin/SearchUI/blob/e507787b08e5fb92b114264d4fb34212233b1ad6/src/app/store/filters/filters.reducer.ts#L7-L26)

## State Selector
The selector is used to get a specific slice of the state object.
```
export const getStartDate = createSelector(
  getFiltersState,
  (state: FiltersState) => state.dateRange.start // Pull out the start date
);
```
[Example selector](https://github.com/asfadmin/SearchUI/blob/e507787b08e5fb92b114264d4fb34212233b1ad6/src/app/store/filters/filters.reducer.ts#L325-L328)

## Using the selector
This is the arrow from the `state` bubble to the component in the diagram.
`store$.select` can be used anywhere the `Store` service can be injected.

```
const startDate$: Observable<Date> = this.store$.select(getStartDate);
```
[example function](https://github.com/asfadmin/SearchUI/blob/e507787b08e5fb92b114264d4fb34212233b1ad6/src/app/services/search-params.service.ts#L116-L124)