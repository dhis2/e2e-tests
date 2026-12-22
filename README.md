## Technology stack

- [Cypress] (https://www.cypress.io/)
- [Allure] (https://docs.qameta.io/): reporting framework

## Local execution

1. Check out the relevant branch:
   E.g. if you are testing a 2.32.x version of DHIS2

   ```sh
   $ git checkout v32
   ```

   or, if you are testing a 2.38.x version of DHIS2

   ```sh
   $ git checkout v38
   ```

2. Install dependencies:

   ```sh
   $ yarn install
   ```

3. Set the environment

   ```sh
   export CYPRESS_LOGIN_USERNAME=<dhis2_superuser>
   export CYPRESS_LOGIN_PASSWORD=<dhis2_superuser_password>
   export CYPRESS_BASE_URL=<instance_URL>  # e.g. https://prep.dhis2.org/2.38dev/
   ...

   see [Environment variables section](#environment-variables) for more configuration options
   ```

4. Adapt the tests to your environment:
   Some of the test feature files include references from the Sierra Leone demo DB. These should be replaced to suit your target DB  
   Check the following feature files and update the parameters in double-quotes (`"`) accordingly:
   ```sh
   ./cypress/e2e/capture.cy.js
   ```
5. Run the tests:

   ```sh
   $ yarn run cy:test
   ```

   or in parallel (using 3 threads):

   ```sh
   $ yarn run cy:parallel
   ```

   or only smoke tests:

   ```sh
   $ export TAGS=smoke
   $ yarn run cy:test (or any other command)
   ```

## Environment variables

| Environment variable   | Description                          | Required | Default value             |
| ---------------------- | ------------------------------------ | -------- | ------------------------- |
| CYPRESS_BASE_URL       | URL of instance under test           | true     | smoke.dhis2.org/dev_smoke |
| CYPRESS_LOGIN_USERNAME | username of user used in tests       | true     | admin                     |
| CYPRESS_LOGIN_PASSWORD | password of user used in tests       | true     | district                  |
| TAGS                   | filter tests matching specified tags | false    |                           |
| RUN_ALL                | read by `scripts/initDataScript.js`: open every object instead of the minimal set (see below) | false    |                           |

## Minimal vs full run

The analytics specs open objects that are discovered on the instance by `scripts/initDataScript.js`, and each test asserts that opening it logs no severe console errors. What a test exercises depends on the kind of object (chart type, layer type, item types on a dashboard), not on the particular object, so opening 284 visualizations mostly repeats the same code paths.

By default `initDataScript.js` therefore writes only a **minimal set** to `cypress.env.json`. Setting `RUN_ALL=true` writes **all** objects:

```sh
RUN_ALL=true node ./scripts/initDataScript.js   # full
node ./scripts/initDataScript.js                # minimal (default)
```

In Jenkins, scheduled runs use the minimal set, except on Wednesdays, when they open everything. (If the Wednesday run is skipped because there is no new DHIS2 build, there is no full run that week.) Run a full one at any time by building with the `run_all` parameter. The build description says which one it was.

### What the minimal set is

One object per distinct combination of the properties below, taken in name order. It is computed on every run, so new kinds of objects on the instance are picked up automatically and nothing needs maintaining by hand.

| Spec / app | Objects (play 2.44) | What one object per group covers |
| --- | --- | --- |
| Data visualizer | 45 of 284 | Chart type (pivot table, column, line, pie, gauge, ...), legend set, kind of data items (indicator, data element, program indicator, reporting rate, ...), program-based or not |
| Maps | 22 of 91 | Combination of layer types (thematic, event, facility, boundary, Earth Engine, external) and the basemap, as each basemap is a different tile provider |
| Event reports | 3 of 31 | Aggregated vs event table, tracker vs event program |
| Event visualizer | 7 of 19 | Chart type, tracker vs event program |
| Line listing | 2 of 7 | Event vs enrollment output, tracker vs event program |
| Dashboards | 9 of 22 | The dashboard app, plus every kind of item rendered in plugin mode: each chart type, each map layer type, event charts/reports, TEXT, MESSAGES, RESOURCES, REPORTS, USERS, APP. Picked as the fewest dashboards that together contain every kind (smaller ones win ties) |
| Apps smoke | 34 of 41 | Every installed app is its own bundle and keeps its test, except the ones in `scripts/excludes.json`, which already get opened by their own spec (dashboard, data visualizer, event reports, event visualizer, line listing, maps, capture) |
| Capture, Android settings | all | Not affected: hand-written flows with their own assertions |

Reasons why this is enough:

- A visualization, map or event object is rendered by the same code whichever object it is, so a failure caused by a chart type, layer type or data-item kind shows up in the representative of its group. Objects in the same group only differ in data and titles.
- A dashboard test opens many objects at once in plugin mode, a different code path from the app that opens them, and it is the only test of the non-chart items (text, messages, resources, reports, users, apps).

What is lost: a bug caused by one object's specific configuration (for example one unusual dimension or a particular legend) is not found by the minimal set. The weekly full run is there to catch these.

To skip an app, add its key from `/api/apps` and the reason to `scripts/excludes.json`.

## Running against an existing instance in Jenkins

[e2e-tests-custom](https://ci.dhis2.org/job/e2e-tests-custom/) runs [Jenkinsfile.custom](Jenkinsfile.custom) against an instance it doesn't create, e.g. one deployed by hand on IM. It does what the scheduled job does once its instance is ready: generate analytics, update Capture and Line Listing from the App Hub, initialize the data (see [Minimal vs full run](#minimal-vs-full-run)) and run the tests. Failed tests make the build unstable, the Allure report is attached to the build.

| Parameter | Default | Description |
| --- | --- | --- |
| `INSTANCE_URL` | | e.g. `https://play.im.dhis2.org/dev`. A URL copied from the browser works too: `/login/`, app paths, queries and fragments are removed |
| `DHIS2_USERNAME` | `admin` | Needs `F_PERFORM_MAINTENANCE` for analytics and app management for the app update |
| `DHIS2_PASSWORD` | `district` | Only used in shell steps without xtrace, so it isn't printed in the log |
| `TEST_BRANCH` | | Empty: `v<major>` of the instance version (`v42` for `2.42.3`), or `master` if that branch doesn't exist |
| `RUN_ALL` | `false` | Open every object instead of the minimal set |
| `ANALYTICS` | `if_missing` | `if_missing`: only when the instance never generated analytics tables. `always` or `skip` |
| `UPDATE_APPS` | `true` | Turn off to test the apps bundled with the instance |
| `TAGS` | | e.g. `smoke`. Empty: all tests |

The job loads the file from `master` with "Pipeline script from SCM" and checks out `TEST_BRANCH` for the tests. Jenkins learns the parameters from the file, so the first build after they change runs with the old ones and stops in "Claim instance". Build again with the new parameters.

Builds against different instances run at the same time. A build against an instance that another running build is testing stops in "Claim instance", as their analytics generation, app installs and Android settings resets would break each other's tests.

## Reporting

### Allure

[Allure](https://docs.qameta.io/allure/) is the framework used to generate a test report. To generate and serve the report, run `yarn run allure:serve`. The report should open in a browser window.


## Notes about specific tests

### Smoke app tests

It checks the apps load correctly. It gets the list of the apps on _jenkins_ using a script `initDataScript` which sets some environment variables for the tests.

To get the list of the apps, a call is made to `/dhis-web-apps/apps-bundle.json` then the webname field is used for running the tests.

To run the tests locally, you can temporarily add this list to `cypress.config.js`. This is how the list would like look like:


```
env: {
    LOGIN_USERNAME: "admin",
    LOGIN_PASSWORD: "district",
    allure: "true",
    grepTags: process.env.TAGS,
    allureResultsPath: "reports/allure-results",
    apps: [
      "dhis-web-aggregate-data-entry",
      "dhis-web-approval",
      "dhis-web-app-management",
      "dhis-web-cache-cleaner",
      "dhis-web-capture",
      "dhis-web-dashboard",
      "dhis-web-data-administration",
      "dhis-web-data-visualizer",
      "dhis-web-data-quality",
      "dhis-web-datastore",
      "dhis-web-event-reports",
      "dhis-web-event-visualizer",
      "dhis-web-import-export",
      "dhis-web-interpretation",
      "dhis-web-maintenance",
      "dhis-web-maps",
      "dhis-web-menu-management",
      "dhis-web-messaging",
      "dhis-web-reports",
      "dhis-web-scheduler",
      "dhis-web-sms-configuration",
      "dhis-web-settings",
      "dhis-web-tracker-capture",
      "dhis-web-translations",
      "dhis-web-usage-analytics",
      "dhis-web-user",
      "dhis-web-user-profile",
    ],
  },
```