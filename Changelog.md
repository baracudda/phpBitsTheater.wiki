## BitsTheater Framework Changelog
### 3.0.0
  1. Features introduced, version numbers can be displayed and now have meaning.
  2. The CSS classes `data-*` have been renamed to `db-*` to avoid HTML5 class conflicts.
  3. SqlBuilder costume class can now handle filters and orderby clauses as well as convert `"="` operations into `" IN ()"` operations if the parameter data is an array.
  4. Actor views will now additionally check `app/views/*` for their named view PHP file before giving a 404 error so that site-wide views can be re-used rather than copied everywhere. The check is done after checking for the actor/action-specific view and the framework-included site-wide view file in use is the `results_as_json.php` view.
  5. The base class object now contains `debugLog()` which does not depend on debug settings in case you want to log something regardless of any of the "is debugging" const or vars such as logging a specific db error.

### 2.4.9
  This version and anything prior was not versioned.