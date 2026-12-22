# Open Food Facts API – Postman test collection

API test project for the legacy Open Food Facts API, built in Postman and run against the **staging** environment. Test products are written with the legacy CGI endpoint and read back through the product endpoint, so most tests are either a single request or a short chain (write → read back).

**Contents**

- [Scope](#scope)
- [Repository contents](#repository-contents)
- [Staging account](#staging-account)
- [How to run](#how-to-run)
- [Collection structure](#collection-structure)
- [Test cases](#test-cases)
- [Observations](#observations)
- [Last run](#last-run)
- [Limitations and not covered](#limitations-and-not-covered)

## Scope

| Item | Value |
|---|---|
| Environment | Open Food Facts staging (`https://world.openfoodfacts.net`) |
| Session | `POST /cgi/session.pl` |
| Create / update product | `POST /cgi/product_jqm2.pl` (form-data) |
| Read product | `GET /api/v3.6/product/{barcode}` |
| User profile | `GET /cgi/user.pl?type=edit` |
| Size | 39 requests, 144 Postman test assertions |

Areas covered: product create/read/update, ingredients change, negative and validation tests for product data, and authentication. Business results of write requests are checked in the response body (`status`, `status_verbose`), not only by the HTTP code, because the API answers write requests with HTTP 200 even when the operation fails.

## Repository contents

| File | Description |
|---|---|
| `OpenFoodFactsAPI.postman_collection.json` | Collection with requests, test scripts and per-request notes (Docs tab) |
| `OFFAPI STAGE.postman_environment.json` | Environment template with empty values |

## Staging account

Write requests (creating and updating products) require an Open Food Facts account. Production and staging have **separate account databases**, so an account created on `openfoodfacts.org` does not work on staging and a second account has to be created on staging.

1. Open the staging site: <https://world.openfoodfacts.net>. Staging is protected by HTTP Basic Auth to keep it out of search engines. If the browser asks for credentials, enter username `off` and password `off`.
2. Use the sign-up option of the site to create an account and fill in the form.
3. Remember the **username** and the password: they go into the `user_id` and `user_pass` environment variables (see [How to run](#how-to-run)). `user_id` is the account username, not the email address.

**API usage form.** The Open Food Facts documentation asks developers to read the terms and conditions of use and to tell the team how the API will be used by filling out a short form (the link is at the top of the [documentation page](https://openfoodfacts.github.io/documentation/docs/Product-Opener/api/)). According to the documentation, this helps them identify API usage and prevent potential bans. The documentation's wording on this has changed over time and is not always consistent about whether the form is mandatory, so check the current page before you start.

Source: [Open Food Facts API documentation](https://openfoodfacts.github.io/documentation/docs/Product-Opener/api/).

## How to run

1. Import both files into Postman and select the `OFFAPI STAGE` environment.
2. Fill in the environment variables (no credentials are stored in the repository):

| Variable | Purpose |
|---|---|
| `base_url` | Staging base URL, `https://world.openfoodfacts.net` |
| `user_agent` | Value of the `User-Agent` header sent with every request |
| `user_id`, `user_pass` | Username and password of your staging account (see [Staging account](#staging-account)) used by the session and write requests |
| `barcode` | Barcode used by the *Create and update product* chain (`9990000000008` was used in the test runs) |
| `app_name`, `app_version`, `app_uuid` | Application identification sent with write requests |
| `username`, `password` | TODO: describe what these are used for |
| `baseline_*` | Filled in by the scripts of the *Ingredients* chain, leave empty |

3. Run **Setup → Cookie** first. Write requests need an authenticated session.
4. Run the whole collection with the Collection Runner. Requests inside a chain (write → verify) must run in the order they are stored.

Basic Auth for the staging environment (`off` / `off`) is set at collection level.

## Collection structure

```
OpenFoodFactsAPI
├── Setup
│   └── Cookie
├── Product
│   ├── Create and update product      (4 requests, chain)
│   ├── Only required fields           (2, chain)
│   ├── Unknown field                  (2, chain)
│   ├── HTML markup in product name    (2, chain)
│   ├── Existing product
│   ├── Non-existent barcode
│   ├── Invalid barcode
│   └── No barcode
├── Ingredients                        (4 requests, chain)
├── Data validation
│   ├── Negative nutrition value       (2, chain)
│   ├── Missing product name           (2, chain)
│   ├── Imaginary category             (2, chain)
│   ├── String instead of number       (2, chain)
│   ├── Special chars in product name  (2, chain)
│   ├── Max length                     (2, chain)
│   ├── Multiple countries handling    (2, chain)
│   └── Create no barcode
└── Auth                               (5 requests)
```

Rule used for the structure: a test that is one request lies directly in its folder; a test made of several requests (for example *POST* and a verifying *GET*) gets its own folder.

## Test cases

**Verification scripts.** In most *Verify* requests the script checks HTTP 200, a JSON response and that the `product` object exists. The returned field values were compared with the POST body manually. Where a script asserts more, it is listed in the *Checks* column.

### Product

| Test | Requests | Checks |
|---|---|---|
| Create and update product | Create a product → Verify created product → Update created product → Verify update | Create: `status = 1`, `status_verbose = "fields saved"`, response time below 3000 ms. Update changes several fields at once (name, quantity, ingredients, categories, allergens, serving size, nutriments) with the same checks |
| Only required fields | Only required fields → Verify product with only required fields | POST with the barcode and application fields only; `status = 1`, `status_verbose = "fields saved"` |
| Unknown POST parameter | Unknown field → Verify unknown fields | Extra form field `qa_unknown_field`. The product barcode matches, the field is absent in the response and `errors` is empty |
| HTML markup in product name | Set HTML markup in product name → Verify HTML markup product name | `product_name` = `<escape><b>Test Product 9</b></escape>` |
| Get existing product | Existing product | HTTP 200, JSON, `product` object present |
| Get non-existent barcode | Non-existent barcode | Barcode `9990000000015`, no assertions yet |
| Get invalid barcode | Invalid barcode | Barcode `123abc%3F%21%2345` (URL-encoded `123abc?!#45`). HTTP 200, `product` present, `product.code` equals `code`, and `code` is `00012345` |
| Get without barcode | No barcode | `GET /api/v3.6/product/`. HTTP 404 and a JSON response |

### Ingredients

| Test | Requests | Checks |
|---|---|---|
| Change ingredients and compare derived data | Set initial ingredients → Verify initial ingredients → Change ingredients → Verify change | The first verification asserts the exact ingredient text and stores baseline values of `ingredients_analysis_tags`, `allergens_tags`, `nutriscore_grade` and `nova_group` in environment variables. After the change the same values are compared with the baseline; the comparison is written to the Postman Console and is not asserted |

### Data validation

| Test | Requests | Input | Checks |
|---|---|---|---|
| Negative nutrition value | Negative nutrition → Verify negative nutrition | `nutriment_fat = -22`, `nutriment_saturated-fat = -8` | Values are returned as `-22` and `-8`, and `data_quality_errors_tags` contains `en:nutrition-packaging-as-sold-100g-value-negative-fat` and `en:nutrition-packaging-as-sold-100g-value-negative-saturated-fat` |
| Missing product name | No product name → Verify no product name | `product_name` is empty | Barcode matches, `product_name` is `""`, and `data_quality_completeness_tags` contains `en:product-name-to-be-completed` |
| Unknown category | Imaginary category → Verify imaginary category | `categories = Imaginary Category` | `categories_tags` contains `en:Imaginary Category`, `categories_properties` is `{}`, `errors` is empty |
| String instead of number | String instead of number → Verify string instead of number | `nutriment_carbohydrates = sixty` | Values compared manually, see [Observations](#observations) |
| Special characters and Unicode | Set special chars in product name → Verify special chars in product name | `Tést product ñ & кириллица 010` | Values compared manually |
| Text length | Set max length product name & ingredients → Verify max length | `product_name` and `ingredients_text_en` of 255, 1,000 and 10,000 characters | Values compared manually |
| Multiple countries | Set multiple countries → Verify multiple countries | `countries = Spain`, `add_countries = France, Germany, Russia` | Values compared manually |
| Create without barcode | Create no barcode | POST without `code` | `status = 0` (rejected), response time below 3000 ms |


### Authentication

| Test | Request | Checks |
|---|---|---|
| User profile | GET User profile | Request with Basic Auth only, no assertions yet |
| Write without session cookie | POST No Cookie session | `status` is not `1` and `status_verbose` is not `"fields saved"` |
| Write with invalid session cookie | POST Invalid Cookie session | `status = 0` and `status_verbose = "no user credentials"` |
| Read without personal session | GET No Cookie session | HTTP 200, JSON, `product` present |
| Read without staging Basic Auth | GET No Basic Auth | HTTP 200, `product.code` matches, `product_name` is a non-empty string |

### Test data

Products created by the tests use barcodes from the `999000000xxxx` range and the brand `OFF QA Test`. Read-only tests use one product that already exists on staging (`3017624010701`).

| Barcode | Used by |
|---|---|
| `{{barcode}}` (value used: `9990000000008`) | Create and update product. The barcode is kept in an environment variable; enter `9990000000008` there or type it into the requests manually |
| `9990000000012` | POST No Cookie session, POST Invalid Cookie session |
| `9990000000015` | Get non-existent barcode (must not exist) |
| `9990000000022` | Ingredients |
| `9990000000029` | Unknown POST parameter |
| `9990000000036` | HTML markup in product name |
| `9990000000039` | Negative nutrition value |
| `9990000000043` | Special characters and Unicode |
| `9990000000046` | Missing product name |
| `9990000000050` | Text length |
| `9990000000053` | String instead of number |
| `9990000000060` | Unknown category |
| `9990000000067` | Multiple countries |
| `9990000000084` | Only required fields |

## Observations

### Behaviour that may deserve attention

- **Non-numeric nutrient value is replaced with 0.** `nutriment_carbohydrates = sixty` was accepted and reported as successful, and the product returned `carbohydrates.value = 0`. Data quality errors were generated, but the value was not rejected.
- **Negative nutrient values are stored.** `-22` fat and `-8` saturated fat were saved and returned. They were flagged in `data_quality_errors_tags`, not rejected.
- **Empty product name is accepted.** The product is created with an empty name and flagged with `en:product-name-to-be-completed`.
- **Unknown category is kept as a new tag.** `Imaginary Category` was stored as `en:Imaginary Category` with no category properties instead of being rejected.
- **Barcode normalization removes non-digit characters.** `12345abc`, `abc12345`, `123abc45` and `123abc?!#45` all returned `00012345`. The documentation describes leading-zero normalization, but handling of alphanumeric input is not explicitly guaranteed. *Status: further investigation required.* Characters such as `?` and `#` must be percent-encoded in the URL (`123abc%3F%21%2345`), otherwise they are parsed as a query string and a fragment and the request is a different one.

### Behaviour as expected

- Write requests return HTTP 200 also when the operation fails; the result is in `status` and `status_verbose`. A POST without a barcode is rejected (`status = 0`), and a POST with an invalid session cookie returns `"no user credentials"`.
- An unknown POST parameter is accepted and ignored: it is not present in the product, and no errors or warnings are returned.
- HTML tags in `product_name` are removed, and the plain text `Test Product 9` is saved.
- Special characters, accented letters and Cyrillic are preserved exactly.
- Text of 255, 1,000 and 10,000 characters in `product_name` and `ingredients_text_en` is stored and returned without truncation.
- `add_countries` adds countries without overwriting the existing one: Spain, France, Germany and Russia are returned.
- Reading a public product works without a personal session and without staging Basic Auth.

## Last run

Run date: 2026-12-21. All assertions passed except six response-time checks, all on write requests that returned HTTP 200. The 3000 ms threshold was chosen by the author and is not taken from a requirement.

| Request | Response time |
|---|---|
| Create a product | 8484 ms |
| Update created product | 4016 ms |
| Negative nutrition | 4166 ms |
| No product name | 4340 ms |
| Imaginary category | 8345 ms |
| String instead of number | 3574 ms |

Response time on the staging server was measured in a single run and may vary.

## Limitations and not covered

- Quantity formats (for example `100 g`, `0.5 L`, `6 x 50 g`) are not tested.
- Not covered by tests: update of a single field only (partial update), sending an identical POST twice, and a non-text value in a text field.
- *Non-existent barcode*, *User profile* and *Setup → Cookie* have no assertions yet.
- Most *Verify* requests do not compare field values automatically; the comparison was done manually.
- In *Ingredients → Verify change* the comparison of baseline and current values is only logged to the Console and does not fail the test.
- Each test was run once; no repeated or parallel runs.
- The tests depend on staging data and on the state left by previous runs.
