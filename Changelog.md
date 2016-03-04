## BitsTheater Framework Changelog

### 3.3.2 (2016-Mar-03)
  1. Cookie management updated to allow HTTPOnly flag
  1. getProp() smarter in that lower case class names figured out just like Actor class names
  1. Registration cap website option added
  1. Costumes with toJson() methods respected if passed to the "results_as_json" view
  1. CommonMySql costume created to help simplify common model tasks.
  1. Newly introduced CSRF protection mechanism debugged
  1. Admin> Settings page now protected by CSRF protection mechanism

### 3.3.1 (2016-Feb-01)
  1. Introduced login auto-lockout after X failed attempts per hour.
  1. Introduced CSRF protection for API's using "ajaj" prefix.
  1. Introduced non-cached-auth for API's using "api" prefix.

### 3.3.0 (2016-Jan-15)
  1. Created a standardized API response object, if desired.
  1. Shutdown code that helps debugging Out of Memeory errors.

### 3.0.0
  1. Features introduced, version numbers can be displayed and now have meaning.
  2. The CSS classes `data-*` have been renamed to `db-*` to avoid HTML5 class conflicts.
  3. SqlBuilder costume class can now handle filters and orderby clauses as well as convert `"="` operations into `" IN ()"` operations if the parameter data is an array.
  4. Actor views will now additionally check `app/views/*` for their named view PHP file before giving a 404 error so that site-wide views can be re-used rather than copied everywhere. The check is done after checking for the actor/action-specific view and the framework-included site-wide view file in use is the `results_as_json.php` view.
  5. The base class object now contains `debugLog()` which does not depend on debug settings in case you want to log something regardless of any of the "is debugging" const or vars such as logging a specific db error.

### 2.4.9
  This version and anything prior was not versioned.