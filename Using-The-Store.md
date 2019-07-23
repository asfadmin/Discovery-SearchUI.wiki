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
```
export const getDateRange = createSelector(
  getFiltersState,
  (state: FiltersState) => state.dateRange
);
```
[Example selector](https://github.com/asfadmin/SearchUI/blob/e507787b08e5fb92b114264d4fb34212233b1ad6/src/app/store/filters/filters.reducer.ts#L325-L328)

## Using the selector
```
const dateRange$: Observable<Date> = this.store$.select(filterStore.getDateRange);
```
[example function](https://github.com/asfadmin/SearchUI/blob/e507787b08e5fb92b114264d4fb34212233b1ad6/src/app/services/search-params.service.ts#L116-L124)