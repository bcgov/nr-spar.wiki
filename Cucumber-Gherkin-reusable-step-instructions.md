# NR-SPAR Existing Step Instructions

Use the reusable Gherkin steps below before requesting new step definitions.
All steps are case-sensitive and should be used as written, except for variable values.

## How To Use This Page

| Rule | Details |
| --- | --- |
| Reuse existing steps first | Before proposing a new step, check whether one of the instructions below already matches your scenario. |
| Keep wording exact | The text of each step should match the instruction exactly, except for values inside quotes or placeholders. |
| Prefer shared CONSEP steps | Moisture and purity pages already share common steps for tables, dates, categories, comments, and activity summary checks. |
| Use Additional Instructions only for new behavior | Add custom instructions only when the current reusable steps do not support the page, action, or assertion you need. |

## Variable Conventions

| Variable Type | Meaning | Example |
| --- | --- | --- |
| `"{path}"` | Application path to visit | `"/dashboard"` |
| `"{segment}"` | URL text expected in the browser address | `"/consep/favourite-activities"` |
| `"{text}"` | Text expected to appear on the page | `"Main activities"` |
| `"{speciesKey}"` | Fixture key for a-class seedlot scenarios | `"pli"` |
| `"{page}"` | Supported CONSEP page name | `"moisture content"`, `"purity content"` |
| `"{replicateNumber}"` | Purity replicate section number | `"1"` |
| `"{rank}"` / `"{index}"` | Impurity rank or row index | `"2"` |
| `"{activityName}"` | Favourite activity row or card name | `"Actual germination count"` |

## Login And Navigation

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `Given I visit the landing page` | none | Opens the public landing page. | `Given I visit the landing page` |
| `When I click the "{provider}" login button` | provider name | Clicks the IDIR or BCeID login button. | `When I click the "idir" login button` |
| `Then I should see the "{logoId}" logo` | login logo id | Confirms the selected login provider page opened. | `Then I should see the "idirLogo" logo` |
| `When I visit "{path}" without logging in` | URL path | Navigates without an authenticated session. | `When I visit "/dashboard" without logging in` |
| `Given I am logged in` | none | Logs in with the configured Cypress credentials. | `Given I am logged in` |
| `When I visit "{path}"` | URL path | Navigates to a page after login. | `When I visit "/dashboard"` |
| `Then the URL should contain "{segment}"` | URL segment | Asserts the current URL contains the expected path text. | `Then the URL should contain "/dashboard"` |
| `Then I can read "{text}"` | visible text | Checks that text is visible on the page. | `Then I can read "Main activities"` |
| `Then I open the user profile panel` | none | Opens the user profile menu. | `Then I open the user profile panel` |
| `Then I should see my login service prefix` | none | Confirms the logged-in identity prefix is visible. | `Then I should see my login service prefix` |
| `Then I should see an email address` | none | Confirms an email address is shown in the profile UI. | `Then I should see an email address` |

## Shared Fixture Steps

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `Given the a-class seedlot fixture is loaded` | none | Loads the a-class seedlot fixture into test context. | `Given the a-class seedlot fixture is loaded` |
| `Given the moisture content fixture is loaded` | none | Loads moisture page content fixture data. | `Given the moisture content fixture is loaded` |
| `Given the moisture seedlot replicate info fixture is loaded` | none | Loads moisture replicate fixture data. | `Given the moisture seedlot replicate info fixture is loaded` |
| `Given the purity content fixture is loaded` | none | Loads purity page content fixture data. | `Given the purity content fixture is loaded` |
| `Given the purity seedlot replicate info fixture is loaded for purity content` | none | Loads purity replicate fixture data. | `Given the purity seedlot replicate info fixture is loaded for purity content` |
| `Given the favourite activities content fixture is loaded` | none | Loads favourite activities page text and table fixture data. | `Given the favourite activities content fixture is loaded` |

## Create A-Class Seedlot

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `When I start a-class seedlot registration` | none | Starts the a-class seedlot registration flow. | `When I start a-class seedlot registration` |
| `Then I should be on the create a-class page` | none | Confirms the create a-class page loaded. | `Then I should be on the create a-class page` |
| `When I fill agency number for "{speciesKey}"` | fixture key | Fills the agency number using fixture data. | `When I fill agency number for "pli"` |
| `When I enter an invalid email` | none | Types a known invalid email into the form. | `When I enter an invalid email` |
| `Then I should see email validation error` | none | Checks the email validation error message. | `Then I should see email validation error` |
| `When I enter a valid email for "{speciesKey}"` | fixture key | Fills a valid email from fixture data. | `When I enter a valid email for "pli"` |
| `When I select seedlot species for "{speciesKey}"` | fixture key | Selects the fixture species for the create form. | `When I select seedlot species for "pli"` |
| `Then default a-class source radio buttons should be validated` | none | Checks default source radio validation state. | `Then default a-class source radio buttons should be validated` |
| `Then default tree seed centre radio buttons should be validated` | none | Checks default tree seed centre radio validation state. | `Then default tree seed centre radio buttons should be validated` |
| `When I set tree seed centre option for "{speciesKey}"` | fixture key | Sets tree seed centre option using fixture data. | `When I set tree seed centre option for "pli"` |
| `Then selected tree seed centre option should be validated for "{speciesKey}"` | fixture key | Confirms selected tree seed centre option. | `Then selected tree seed centre option should be validated for "pli"` |
| `Then default location within BC radio buttons should be validated` | none | Checks default within-BC validation state. | `Then default location within BC radio buttons should be validated` |
| `When I set location within BC option for "{speciesKey}"` | fixture key | Sets the within-BC option using fixture data. | `When I set location within BC option for "pli"` |
| `Then selected location within BC option should be validated for "{speciesKey}"` | fixture key | Confirms selected within-BC option. | `Then selected location within BC option should be validated for "pli"` |
| `When I submit the create seedlot form` | none | Submits the create a-class seedlot form. | `When I submit the create seedlot form` |
| `Then I should be on the creation success page` | none | Confirms successful seedlot creation. | `Then I should be on the creation success page` |
| `Then I store created seedlot number for "{speciesKey}"` | fixture key | Stores the created seedlot number for later scenarios. | `Then I store created seedlot number for "pli"` |

## Seedlot Dashboard

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `When I visit the seedlot dashboard page` | none | Opens the seedlot dashboard page. | `When I visit the seedlot dashboard page` |
| `Then I can see the title "{title}"` | visible title | Checks the page title text. | `Then I can see the title "Seedlots"` |
| `Then I can see the section title "{title}"` | section title | Checks a dashboard section title. | `Then I can see the section title "My seedlots"` |
| `Then I can see the section subtitle "{subtitle}"` | section subtitle | Checks a dashboard section subtitle. | `Then I can see the section subtitle "Track your registrations"` |
| `When I view the seedlot species table` | none | Opens or focuses the seedlot species table. | `When I view the seedlot species table` |
| `Then all seedlot species should exist in the seedlot table` | none | Verifies stored seedlot species appear in the dashboard table. | `Then all seedlot species should exist in the seedlot table` |

## Seedlot Detail

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `Given I open a seedlot detail page for a saved seedlot number` | none | Opens a stored seedlot detail page using previously saved data. | `Given I open a seedlot detail page for a saved seedlot number` |
| `Then I can see the seedlot number in the title` | none | Checks the seedlot number in the browser title area. | `Then I can see the seedlot number in the title` |
| `Then I can see the seedlot number in the page header` | none | Checks the seedlot number in the page header. | `Then I can see the seedlot number in the page header` |
| `Then the status and edit action follow seedlot rules` | none | Verifies status display and edit button rules. | `Then the status and edit action follow seedlot rules` |
| `Then I can see registration progress labels in order:` | data table | Verifies the progress labels match the expected ordered table. | `Then I can see registration progress labels in order:` |
| `Then I can open edit seedlot form from the progress section` | none | Opens the edit seedlot form from the progress area. | `Then I can open edit seedlot form from the progress section` |
| `Then I can see the seedlot summary title` | none | Checks the seedlot summary heading. | `Then I can see the seedlot summary title` |
| `Then I can see seedlot summary core fields` | none | Verifies core seedlot summary fields. | `Then I can see seedlot summary core fields` |
| `Then I can see seedlot summary status field` | none | Checks the summary status field. | `Then I can see seedlot summary status field` |
| `Then I can see seedlot summary approved at field` | none | Checks the summary approved-at field. | `Then I can see seedlot summary approved at field` |
| `Then I can see applicant and seedlot information title` | none | Checks the applicant information section title. | `Then I can see applicant and seedlot information title` |
| `Then I can see applicant identity fields match fixture` | none | Verifies applicant identity values against fixture data. | `Then I can see applicant identity fields match fixture` |
| `Then I can see applicant source field match fixture` | none | Verifies source field against fixture data. | `Then I can see applicant source field match fixture` |
| `Then I can see registration and within BC values match fixture` | none | Verifies registration and within-BC values against fixture data. | `Then I can see registration and within BC values match fixture` |

## My Seedlots

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `When I click the register a new seedlot button` | none | Starts a new seedlot registration from My Seedlots. | `When I click the register a new seedlot button` |
| `When I open a seedlot row from the table` | none | Opens the first relevant seedlot row from the My Seedlots table. | `When I open a seedlot row from the table` |
| `When I search for "{searchText}" in the my seedlots search field` | search text | Searches within the My Seedlots table. | `When I search for "Pli" in the my seedlots search field` |
| `Then the first visible seedlot species should match fixture key "{fixtureKey}"` | fixture key | Verifies the first visible species matches fixture data. | `Then the first visible seedlot species should match fixture key "pli"` |
| `Then the pagination total should be at least the expected fixture-based seedlot count` | none | Confirms pagination total is large enough for the stored fixture data. | `Then the pagination total should be at least the expected fixture-based seedlot count` |
| `When I sort the my seedlots table by "{column}"` | supported sort column | Sorts the My Seedlots table by the specified column. | `When I sort the my seedlots table by "Seedlot number"` |
| `Then the my seedlots table should be sorted by "{column}"` | supported sort column | Verifies the table sorting order for the specified column. | `Then the my seedlots table should be sorted by "Seedlot number"` |

## Shared CONSEP Steps

These steps are reusable across the moisture and purity manual testing activity pages.

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `Then the activity results table has loaded` | none | Waits for the activity results table to finish loading. | `Then the activity results table has loaded` |
| `Then the activity results table should show these columns:` | data table | Verifies the table headers match the expected list. | `Then the activity results table should show these columns:` |
| `Then the activity summary should match the seedlot replicate info` | none | Verifies the activity summary against loaded replicate fixture data. | `Then the activity summary should match the seedlot replicate info` |
| `When I set the "{page}" start date to "{dateValue}"` | page name, date value | Sets a shared CONSEP start date field. | `When I set the "purity content" start date to "2025/06/10"` |
| `When I set the "{page}" end date to "{dateValue}"` | page name, date value | Sets a shared CONSEP end date field. | `When I set the "purity content" end date to "2025/06/11"` |
| `When I set the "{page}" start date to "{dateValue}", expect a date validation error` | page name, date value | Sets an invalid start date and expects a validation error. | `When I set the "moisture content" start date to "2025/06/15", expect a date validation error` |
| `When I select the "{page}" page category "{category}"` | page name, category | Selects a category on a shared CONSEP page. | `When I select the "purity content" page category "Quality assurance"` |
| `Then the "{page}" page category should be "{category}"` | page name, category | Confirms the selected category value. | `Then the "purity content" page category should be "Quality assurance"` |
| `Then the "{page}" comment input should have placeholder` | page name | Checks the expected comment placeholder text. | `Then the "purity content" comment input should have placeholder` |
| `When I enter the "{page}" page comment` | page name | Types the predefined test comment for the selected page. | `When I enter the "purity content" page comment` |
| `Then the "{page}" page comment should be visible` | page name | Confirms the entered page comment is visible. | `Then the "purity content" page comment should be visible` |

Supported page values:

| Page Value | Supported In |
| --- | --- |
| `"moisture content"` | Moisture content feature scenarios |
| `"purity content"` | Purity content feature scenarios |

## CONSEP Moisture Content

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `Given moisture content API responses are mocked` | none | Registers the moisture API intercepts for testing. | `Given moisture content API responses are mocked` |
| `Then I can see the moisture content page title` | none | Checks the moisture content page title. | `Then I can see the moisture content page title` |
| `Then I can see the activity results table title` | none | Checks the activity results table title on the moisture page. | `Then I can see the activity results table title` |
| `Then the moisture activity results table initially shows {int} rows` | row count | Checks the initial moisture table row count. | `Then the moisture activity results table initially shows 3 rows` |
| `When I add a new moisture replicate row` | none | Adds a new moisture replicate row. | `When I add a new moisture replicate row` |
| `Then the moisture activity results table shows {int} rows` | row count | Checks the updated row count after adding a row. | `Then the moisture activity results table shows 4 rows` |
| `When I enter "{value}" in the last moisture row container id field` | input value | Types into the last row container id field. | `When I enter "10011" in the last moisture row container id field` |
| `Then the last moisture row should show the container id validation error` | none | Checks the container id validation error. | `Then the last moisture row should show the container id validation error` |
| `When I enter "{value}" in the last moisture row container weight field` | input value | Types into the last row container weight field. | `When I enter "10011" in the last moisture row container weight field` |
| `Then the last moisture row should show the container weight validation error` | none | Checks the container weight validation error. | `Then the last moisture row should show the container weight validation error` |
| `When I enter "{value}" in the last moisture row fresh seed field` | input value | Types into the last row fresh seed field. | `When I enter "10011" in the last moisture row fresh seed field` |
| `Then the last moisture row should show the fresh seed validation error` | none | Checks the fresh seed validation error. | `Then the last moisture row should show the fresh seed validation error` |
| `When I enter "{value}" in the last moisture row container and dry weight field` | input value | Types into the last row container and dry weight field. | `When I enter "10011" in the last moisture row container and dry weight field` |
| `Then the last moisture row should show the container and dry weight validation error` | none | Checks the container and dry weight validation error. | `Then the last moisture row should show the container and dry weight validation error` |
| `When I calculate average moisture content from accepted replicates` | none | Checks all accepted replicate boxes and calculates average MC. | `When I calculate average moisture content from accepted replicates` |
| `Then the activity summary result value should equal the calculate-average API response` | none | Verifies the activity summary result against the mocked average calculation response. | `Then the activity summary result value should equal the calculate-average API response` |

## CONSEP Purity Content

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `Given purity content API responses are mocked` | none | Registers the purity API intercepts for testing. | `Given purity content API responses are mocked` |
| `Then I can see the purity content page title` | none | Checks the purity content page title. | `Then I can see the purity content page title` |
| `Then I can see the activity results table title for purity content` | none | Checks the purity activity results table title. | `Then I can see the activity results table title for purity content` |
| `Then I can see the impurities section title` | none | Confirms the impurities section title is visible. | `Then I can see the impurities section title` |
| `When I add an impurity row for replicate "{replicateNumber}"` | replicate number | Adds an impurity row within a replicate section. | `When I add an impurity row for replicate "1"` |
| `When I select impurity type "{impurityType}" for replicate "{replicateNumber}" rank "{rank}"` | impurity type, replicate number, rank | Selects an impurity type for a specific replicate and rank. | `When I select impurity type "DUS" for replicate "1" rank "1"` |
| `Then impurity rank "{rank}" for replicate "{replicateNumber}" should show type "{impurityType}"` | rank, replicate number, impurity type | Confirms the impurity row rank and selected type. | `Then impurity rank "1" for replicate "1" should show type "DUS"` |
| `When I delete impurity row with rank "{rank}" for replicate "{replicateNumber}"` | rank, replicate number | Deletes an impurity row from a replicate section. | `When I delete impurity row with rank "2" for replicate "1"` |
| `Then impurity at index "{index}" for replicate "{replicateNumber}" should have rank "{rank}"` | index, replicate number, rank | Confirms impurity rows were renumbered as expected. | `Then impurity at index "2" for replicate "1" should have rank "2"` |
| `When I add {int} impurity rows for replicate "{replicateNumber}"` | row count, replicate number | Adds multiple impurity rows to a replicate section. | `When I add 10 impurity rows for replicate "2"` |
| `Then the add impurity button should not be visible for replicate "{replicateNumber}"` | replicate number | Confirms the add impurity button is no longer available. | `Then the add impurity button should not be visible for replicate "2"` |
| `Then I should see the maximum impurity error for replicate "{replicateNumber}"` | replicate number | Checks the maximum impurity inline validation message. | `Then I should see the maximum impurity error for replicate "2"` |

## CONSEP Favourite Activities

| Instruction | Variables | Description | Example |
| --- | --- | --- | --- |
| `Given favourite activities API responses are mocked` | none | Registers the favourite activities in-memory API mocks. | `Given favourite activities API responses are mocked` |
| `Given favourite activities include:` | data table | Seeds favourite activities in the mocked store using a data table of activity names. | `Given favourite activities include:` |
| `Then I can see the empty favourite section title` | none | Checks the empty-state title on the favourite activities page. | `Then I can see the empty favourite section title` |
| `Then I can see the empty favourite section subtitle` | none | Checks the empty-state subtitle on the favourite activities page. | `Then I can see the empty favourite section subtitle` |
| `When I open the add favourite activity modal` | none | Opens the add favourite activity modal. | `When I open the add favourite activity modal` |
| `Then I can see the favourite activity modal` | none | Confirms the add favourite activity modal is visible. | `Then I can see the favourite activity modal` |
| `When I close the favourite activity modal` | none | Closes the add favourite activity modal. | `When I close the favourite activity modal` |
| `Then I should not see the favourite activity modal` | none | Confirms the modal is no longer visible. | `Then I should not see the favourite activity modal` |
| `When I search favourite activities for "{term}"` | search term | Filters activities in the modal search UI. | `When I search favourite activities for "germination"` |
| `Then I should see favourite activity row "{activityName}"` | activity name | Confirms an expected activity row is visible in the modal table. | `Then I should see favourite activity row "Actual germination count"` |
| `When I select favourite activities:` | data table | Selects multiple favourite activity rows from the modal table. | `When I select favourite activities:` |
| `When I submit favourite activity modal` | none | Submits the modal and saves the selected favourites. | `When I submit favourite activity modal` |
| `Then I should see favourite card "{activityName}"` | activity name | Confirms a favourite activity card is visible on the page. | `Then I should see favourite card "CSP request"` |
| `Then I should not see favourite card "{activityName}"` | activity name | Confirms a favourite activity card is absent. | `Then I should not see favourite card "Actual germination count"` |
| `When I highlight favourite card "{activityName}"` | activity name | Uses the card overflow menu to highlight a favourite card. | `When I highlight favourite card "Actual germination count"` |
| `Then favourite card "{activityName}" should be highlighted` | activity name | Confirms the card is shown in highlighted state. | `Then favourite card "Actual germination count" should be highlighted` |
| `When I delete favourite card "{activityName}"` | activity name | Uses the card overflow menu to delete a favourite card. | `When I delete favourite card "Actual germination count"` |
| `When I select the first 12 favourite activities` | none | Sets modal pagination to 15 items and selects the first 12 fixture rows. | `When I select the first 12 favourite activities` |
| `Then unselected favourite activity checkboxes should be disabled` | none | Confirms remaining activity checkboxes are disabled after 12 selections. | `Then unselected favourite activity checkboxes should be disabled` |

## Notes For New Test Requests

| If you need... | Check these reusable areas first |
| --- | --- |
| Login or redirects | Login and Navigation |
| Shared seedlot setup data | Shared Fixture Steps |
| Create flow coverage | Create A-Class Seedlot |
| Seedlot list, detail, or dashboard assertions | Seedlot Dashboard, Seedlot Detail, My Seedlots |
| Shared manual activity page behaviors | Shared CONSEP Steps |
| Moisture-specific actions | CONSEP Moisture Content |
| Purity-specific impurity actions | CONSEP Purity Content |
| Favourite activity modal or card interactions | CONSEP Favourite Activities |

If your requested scenario can be expressed by combining the steps above, use the existing instructions as-is. If not, describe the missing behavior in the issue's Additional Instructions section.
