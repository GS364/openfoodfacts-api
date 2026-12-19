{
  "info": {
    "_postman_id": "2abe1e3a-9809-4487-a79e-639da2f4c507",
    "name": "OpenFoodFactsAPI",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
    "_exporter_id": "39991378"
  },
  "item": [
    {
      "name": "Functional",
      "item": [
        {
          "name": "Retrieve a product",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Response contains a product object\", function () {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body).to.have.property(\"product\");",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/3017624010701",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "3017624010701"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Create a product",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Product Saved\", function () {",
                  "    const body = pm.response.json();",
                  "",
                  "    pm.expect(body.status).to.eql(1);",
                  "    pm.expect(body.status_verbose).to.eql(\"fields saved\");",
                  "});",
                  "",
                  "pm.test(\"Response time is below 3000 ms\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});",
                  ""
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "user_id",
                  "value": "{{user_id}}",
                  "type": "text"
                },
                {
                  "key": "password",
                  "value": "{{user_pass}}",
                  "type": "text"
                },
                {
                  "key": "code",
                  "value": "9990000000008",
                  "type": "text"
                },
                {
                  "key": "product_name",
                  "value": "Test Product 001",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "100 g",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Retrieve created product",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Response contains a product object\", function () {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body).to.have.property(\"product\");",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/{{barcode}}",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "{{barcode}}"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Change created product",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Product Saved\", function () {",
                  "    const body = pm.response.json();",
                  "",
                  "    pm.expect(body.status).to.eql(1);",
                  "    pm.expect(body.status_verbose).to.eql(\"fields saved\");",
                  "});",
                  "",
                  "pm.test(\"Response time is below 3000 ms\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});",
                  ""
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "code",
                  "value": "9990000000008",
                  "type": "text"
                },
                {
                  "key": "product_name",
                  "value": "Hazelnut Chocolate Bar",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "45 g",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                },
                {
                  "key": "ingredients_text_en",
                  "value": "Milk chocolate 60%, roasted hazelnuts 20%, sugar, cocoa butter, skimmed milk powder, emulsifier: sunflower lecithin, natural vanilla flavouring.",
                  "type": "text"
                },
                {
                  "key": "categories",
                  "value": "Snacks, Sweet snacks, Chocolate bars",
                  "type": "text"
                },
                {
                  "key": "allergens",
                  "value": "en:milk, en:nuts",
                  "type": "text"
                },
                {
                  "key": "serving_size",
                  "value": "45 g",
                  "type": "text"
                },
                {
                  "key": "nutriment_energy-kcal",
                  "value": "545",
                  "type": "text"
                },
                {
                  "key": "nutriment_fat",
                  "value": "34",
                  "type": "text"
                },
                {
                  "key": "nutriment_saturated-fat",
                  "value": "13",
                  "type": "text"
                },
                {
                  "key": "nutriment_carbohydrates",
                  "value": "48",
                  "type": "text"
                },
                {
                  "key": "nutriment_sugars",
                  "value": "42",
                  "type": "text"
                },
                {
                  "key": "nutriment_proteins",
                  "value": "9",
                  "type": "text"
                },
                {
                  "key": "nutriment_salt",
                  "value": "0.15",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Initial Ingredients",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Product Saved\", function () {",
                  "    const body = pm.response.json();",
                  "",
                  "    pm.expect(body.status).to.eql(1);",
                  "    pm.expect(body.status_verbose).to.eql(\"fields saved\");",
                  "});",
                  "",
                  "pm.test(\"Response time is below 3000 ms\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});",
                  ""
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "code",
                  "value": "9990000000022",
                  "type": "text"
                },
                {
                  "key": "product_name",
                  "value": "Coca-Cola Test Ingridients",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "330 ml",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                },
                {
                  "key": "ingredients_text_en",
                  "value": "Carbonated water, sugar, colour: E150d, phosphoric acid, natural flavourings including caffeine",
                  "type": "text"
                },
                {
                  "key": "categories",
                  "value": "Beverages, Carbonated drinks, Sodas",
                  "type": "text"
                },
                {
                  "key": "nutriment_energy-kcal",
                  "value": "42",
                  "type": "text"
                },
                {
                  "key": "nutriment_fat",
                  "value": "0",
                  "type": "text"
                },
                {
                  "key": "nutriment_saturated-fat",
                  "value": "0",
                  "type": "text"
                },
                {
                  "key": "nutriment_carbohydrates",
                  "value": "10.6",
                  "type": "text"
                },
                {
                  "key": "nutriment_sugars",
                  "value": "10.6",
                  "type": "text"
                },
                {
                  "key": "nutriment_proteins",
                  "value": "0",
                  "type": "text"
                },
                {
                  "key": "nutriment_salt",
                  "value": "0",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Ingredients",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "const body = pm.response.json();",
                  "const product = body.product;",
                  "",
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Product exists\", function () {",
                  "    pm.expect(product).to.be.an(\"object\");",
                  "});",
                  "",
                  "pm.test(\"Product Barcode\", function () {",
                  "    pm.expect(product.code).to.eql(\"9990000000022\");",
                  "});",
                  "",
                  "pm.test(\"Initial Coca-Cola ingredients are correct\", function () {",
                  "    pm.expect(product.ingredients_text).to.eql(",
                  "        \"Carbonated water, sugar, colour: E150d, phosphoric acid, natural flavourings including caffeine\"",
                  "    );",
                  "});",
                  "",
                  "",
                  "pm.environment.set(",
                  "    \"baseline_ingredients_analysis\",",
                  "    JSON.stringify(product.ingredients_analysis_tags || [])",
                  ");",
                  "",
                  "pm.environment.set(",
                  "    \"baseline_allergens\",",
                  "    JSON.stringify(product.allergens_tags || [])",
                  ");",
                  "",
                  "pm.environment.set(",
                  "    \"baseline_nutriscore\",",
                  "    String(product.nutriscore_grade ?? \"not_available\")",
                  ");",
                  "",
                  "pm.environment.set(",
                  "    \"baseline_nova\",",
                  "    String(product.nova_group ?? \"not_available\")",
                  ");",
                  "",
                  "pm.test(\"Baseline indicators were captured\", function () {",
                  "    pm.expect(pm.environment.get(\"baseline_ingredients_analysis\")).to.not.be.undefined;",
                  "    pm.expect(pm.environment.get(\"baseline_allergens\")).to.not.be.undefined;",
                  "    pm.expect(pm.environment.get(\"baseline_nutriscore\")).to.not.be.undefined;",
                  "    pm.expect(pm.environment.get(\"baseline_nova\")).to.not.be.undefined;",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/9990000000022",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "9990000000022"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Change Ingredients",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Product Saved\", function () {",
                  "    const body = pm.response.json();",
                  "",
                  "    pm.expect(body.status).to.eql(1);",
                  "    pm.expect(body.status_verbose).to.eql(\"fields saved\");",
                  "});",
                  "",
                  "pm.test(\"Response time is below 3000 ms\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "code",
                  "value": "9990000000022",
                  "type": "text"
                },
                {
                  "key": "product_name",
                  "value": "Coca-Cola Test Ingridients",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "330 ml",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                },
                {
                  "key": "ingredients_text_en",
                  "value": "Carbonated water, sugar, caramel colour (E150d), phosphoric acid, natural flavourings, caffeine, acidity regulator: citric acid",
                  "type": "text"
                },
                {
                  "key": "categories",
                  "value": "Beverages, Carbonated drinks, Sodas",
                  "type": "text"
                },
                {
                  "key": "nutriment_energy-kcal",
                  "value": "42",
                  "type": "text"
                },
                {
                  "key": "nutriment_fat",
                  "value": "0",
                  "type": "text"
                },
                {
                  "key": "nutriment_saturated-fat",
                  "value": "0",
                  "type": "text"
                },
                {
                  "key": "nutriment_carbohydrates",
                  "value": "10.6",
                  "type": "text"
                },
                {
                  "key": "nutriment_sugars",
                  "value": "10.6",
                  "type": "text"
                },
                {
                  "key": "nutriment_proteins",
                  "value": "0",
                  "type": "text"
                },
                {
                  "key": "nutriment_salt",
                  "value": "0",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Ingredients Aftercheck",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "const body = pm.response.json();",
                  "const product = body.product;",
                  "",
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Product exists\", function () {",
                  "    pm.expect(product).to.be.an(\"object\");",
                  "});",
                  "",
                  "",
                  "const oldIngredientsAnalysis = JSON.parse(",
                  "    pm.environment.get(\"baseline_ingredients_analysis\")",
                  ");",
                  "",
                  "const oldAllergens = JSON.parse(",
                  "    pm.environment.get(\"baseline_allergens\")",
                  ");",
                  "",
                  "const oldNutriscore = pm.environment.get(\"baseline_nutriscore\");",
                  "const oldNova = pm.environment.get(\"baseline_nova\");",
                  "",
                  "pm.test(\"Ingredients analysis comparison\", function () {",
                  "    const current = product.ingredients_analysis_tags || [];",
                  "    console.log(\"Before:\", oldIngredientsAnalysis);",
                  "    console.log(\"After:\", current);",
                  "    console.log(",
                  "        \"Ingredients analysis changed:\",",
                  "        JSON.stringify(oldIngredientsAnalysis) !== JSON.stringify(current)",
                  "    );",
                  "});",
                  "",
                  "pm.test(\"Allergens comparison\", function () {",
                  "    const current = product.allergens_tags || [];",
                  "    console.log(\"Before:\", oldAllergens);",
                  "    console.log(\"After:\", current);",
                  "    console.log(",
                  "        \"Allergens changed:\",",
                  "        JSON.stringify(oldAllergens) !== JSON.stringify(current)",
                  "    );",
                  "});",
                  "",
                  "pm.test(\"Nutri-Score comparison\", function () {",
                  "    const current = String(product.nutriscore_grade ?? \"not_available\");",
                  "    console.log(\"Before:\", oldNutriscore);",
                  "    console.log(\"After:\", current);",
                  "    console.log(\"Nutri-Score changed:\", oldNutriscore !== current);",
                  "});",
                  "",
                  "pm.test(\"NOVA comparison\", function () {",
                  "    const current = String(product.nova_group ?? \"not_available\");",
                  "    console.log(\"Before:\", oldNova);",
                  "    console.log(\"After:\", current);",
                  "    console.log(\"NOVA changed:\", oldNova !== current);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/9990000000022",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "9990000000022"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Retrieve non-existent barcode",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "type": "text"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/9990000000015",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "9990000000015"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Create No Barcode",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Product Rejected\", function () {",
                  "    const body = pm.response.json();",
                  "",
                  "    pm.expect(body.status).to.eql(0);",
                  "});",
                  "",
                  "pm.test(\"Response time is below 3000 ms\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});",
                  ""
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "product_name",
                  "value": "Test Product 002 No Barcode",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "100 g",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                },
                {
                  "key": "categories",
                  "value": "Snacks",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        }
      ],
      "description": "### Functional Tests\n\n**Purpose:** Verify the core product management functionality of the Open Food Facts API.\n\n**Scope:** 10 test cases covering:\n\n- Product retrieval (GET)\n    \n- Product creation (POST)\n    \n- Product updates and partial updates (POST according to legacy)\n    \n- Data persistence and consistency\n    \n- Authentication-related behavior\n    \n- Missing and invalid input handling\n    \n- Repeated requests and ingredient updates\n    \n\n**Validation:** Requests are validated using Postman scripts, checking HTTP status codes, response structure, operation status and persisted product data.\n\n**Environment:** Open Food Facts Staging API.\n\n**Test Type:** Manual API Testing"
    },
    {
      "name": "Negative",
      "item": [
        {
          "name": "Incorrect Barcode",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Response contains a product object\", function () {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body).to.have.property(\"product\");",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/123abc45",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "123abc45"
              ]
            },
            "description": "**Barcode normalization - alphanumeric input**\n\n- Input: `12345abc`, `abc12345`, `123abc45`.\n    \n- Actual: all three requests return product `00012345`.\n    \n- Observation: non-numeric characters appear to be ignored during barcode processing.\n    \n- Documentation: automatic barcode normalization is supported, but alphanumeric character handling is not explicitly documented. Should be investigated."
          },
          "response": []
        },
        {
          "name": "No Barcode",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 404\", function () {",
                  "    pm.response.to.have.status(404);",
                  "});",
                  "",
                  "pm.test(\"Response is JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Response time is acceptable\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                ""
              ]
            },
            "description": "**Barcode normalization - alphanumeric input**\n\n- Input: `12345abc`, `abc12345`, `123abc45`.\n    \n- Actual: all three requests return product `00012345`.\n    \n- Observation: non-numeric characters appear to be ignored during barcode processing.\n    \n- Documentation: automatic barcode normalization is supported, but alphanumeric character handling is not explicitly documented. Should be investigated."
          },
          "response": []
        },
        {
          "name": "Negative nutrition",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Product Saved\", function () {",
                  "    const body = pm.response.json();",
                  "",
                  "    pm.expect(body.status).to.eql(1);",
                  "    pm.expect(body.status_verbose).to.eql(\"fields saved\");",
                  "});",
                  "",
                  "pm.test(\"Response time is below 3000 ms\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});",
                  ""
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "code",
                  "value": "9990000000039",
                  "type": "text"
                },
                {
                  "key": "product_name",
                  "value": "Test Product 003 Negative nutrition",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "100 g",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                },
                {
                  "key": "ingredients_text_en",
                  "value": "Wheat flour, sugar, palm oil, cocoa powder, hazelnuts, skimmed milk powder, salt",
                  "type": "text"
                },
                {
                  "key": "categories",
                  "value": "Snacks, Sweet snacks, Sweet Biscuits",
                  "type": "text"
                },
                {
                  "key": "nutriment_energy-kcal",
                  "value": "480",
                  "type": "text"
                },
                {
                  "key": "nutriment_fat",
                  "value": "-22",
                  "type": "text"
                },
                {
                  "key": "nutriment_saturated-fat",
                  "value": "-8",
                  "type": "text"
                },
                {
                  "key": "nutriment_carbohydrates",
                  "value": "62",
                  "type": "text"
                },
                {
                  "key": "nutriment_sugars",
                  "value": "28",
                  "type": "text"
                },
                {
                  "key": "nutriment_proteins",
                  "value": "7",
                  "type": "text"
                },
                {
                  "key": "nutriment_salt",
                  "value": "0.8",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Retrieve Negative Nutrition",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "const body = pm.response.json();",
                  "const product = body.product;",
                  "",
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Product exists\", function () {",
                  "    pm.expect(product).to.be.an(\"object\");",
                  "});",
                  "",
                  "pm.test(\"Negative fat Saved\", function () {",
                  "    pm.expect(product.nutrition.aggregated_set.nutrients.fat.value).to.eql(-22);",
                  "});",
                  "",
                  "pm.test(\"Negative saturated fat Saved\", function () {",
                  "    pm.expect(product.nutrition.aggregated_set.nutrients[\"saturated-fat\"].value).to.eql(-8);",
                  "});",
                  "",
                  "const errors = product.data_quality_errors_tags || [];",
                  "",
                  "console.log(\"=== DATA QUALITY ERRORS ===\");",
                  "",
                  "errors.forEach(error => {",
                  "    console.warn(\"⚠️ DATA QUALITY ERROR:\", error);",
                  "});",
                  "",
                  "pm.test(\"Negative nutrition values are flagged\", function () {",
                  "    pm.expect(errors).to.include(",
                  "        \"en:nutrition-packaging-as-sold-100g-value-negative-fat\"",
                  "    );",
                  "",
                  "    pm.expect(errors).to.include(",
                  "        \"en:nutrition-packaging-as-sold-100g-value-negative-saturated-fat\"",
                  "    );",
                  "});",
                  "",
                  "console.log(\"All data quality errors:\", errors);"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/9990000000039",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "9990000000039"
              ]
            }
          },
          "response": []
        },
        {
          "name": "No product name",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Product Saved\", function () {",
                  "    const body = pm.response.json();",
                  "",
                  "    pm.expect(body.status).to.eql(1);",
                  "    pm.expect(body.status_verbose).to.eql(\"fields saved\");",
                  "});",
                  "",
                  "pm.test(\"Response time is below 3000 ms\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});",
                  ""
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "code",
                  "value": "9990000000039",
                  "type": "text"
                },
                {
                  "key": "product_name",
                  "value": "Test Product 003 Negative nutrition",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "100 g",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                },
                {
                  "key": "ingredients_text_en",
                  "value": "Wheat flour, sugar, palm oil, cocoa powder, hazelnuts, skimmed milk powder, salt",
                  "type": "text"
                },
                {
                  "key": "categories",
                  "value": "Snacks, Sweet snacks, Sweet Biscuits",
                  "type": "text"
                },
                {
                  "key": "nutriment_energy-kcal",
                  "value": "480",
                  "type": "text"
                },
                {
                  "key": "nutriment_fat",
                  "value": "-22",
                  "type": "text"
                },
                {
                  "key": "nutriment_saturated-fat",
                  "value": "-8",
                  "type": "text"
                },
                {
                  "key": "nutriment_carbohydrates",
                  "value": "62",
                  "type": "text"
                },
                {
                  "key": "nutriment_sugars",
                  "value": "28",
                  "type": "text"
                },
                {
                  "key": "nutriment_proteins",
                  "value": "7",
                  "type": "text"
                },
                {
                  "key": "nutriment_salt",
                  "value": "0.8",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Retrieve No product name",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "const body = pm.response.json();",
                  "const product = body.product;",
                  "",
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Product exists\", function () {",
                  "    pm.expect(product).to.be.an(\"object\");",
                  "});",
                  "",
                  "pm.test(\"Product Barcode matches\", function () {",
                  "    pm.expect(product.code).to.eql(\"9990000000046\");",
                  "});",
                  "",
                  "pm.test(\"Product name is empty\", function () {",
                  "    pm.expect(product.product_name).to.eql(\"\");",
                  "});",
                  "",
                  "pm.test(\"Missing product name is flagged\", function () {",
                  "    pm.expect(product.data_quality_completeness_tags).to.include(",
                  "        \"en:product-name-to-be-completed\"",
                  "    );",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/9990000000046",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "9990000000046"
              ]
            }
          },
          "response": []
        }
      ],
      "description": "### Negative Tests\n\n**Purpose:** ~~Verify the core product management functionality of the Open Food Facts API.~~\n\n**Scope:** ~~10~~ test cases covering:\n\n- ~~Product retrieval (GET)~~\n    \n- ~~Product creation (POST)~~\n    \n- ~~Product updates and partial updates (POST according to legacy)~~\n    \n- ~~Data persistence and consistency~~\n    \n- ~~Authentication-related behavior~~\n    \n- ~~Missing and invalid input handling~~\n    \n- ~~Repeated requests and ingredient updates~~\n    \n\n**Validation:** Requests are validated using Postman scripts, checking HTTP status codes, response structure, operation status and persisted product data.\n\n**Environment:** Open Food Facts Staging API.\n\n**Test Type:** Manual API Testing"
    },
    {
      "name": "Validation",
      "item": []
    },
    {
      "name": "Auth",
      "item": [
        {
          "name": "No Cookie session",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"POST no Cookie\", function () {",
                  "    const body = pm.response.json();",
                  "",
                  "    pm.expect(body.status).not.to.eql(1);",
                  "    pm.expect(body.status_verbose).not.to.eql(\"fields saved\");",
                  "});",
                  "",
                  "pm.test(\"Response time is below 3000 ms\", function () {",
                  "    pm.expect(pm.response.responseTime).to.be.below(3000);",
                  "});",
                  ""
                ]
              }
            }
          ],
          "protocolProfileBehavior": {
            "disableCookies": true
          },
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "code",
                  "value": "9990000000012",
                  "type": "text"
                },
                {
                  "key": "product_name",
                  "value": "Test Product No Cookie",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "100 g",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        },
        {
          "name": "Invalid Cookie session",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "const body = pm.response.json();",
                  "",
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is valid JSON\", function () {",
                  "    pm.expect(body).to.be.an(\"object\");",
                  "});",
                  "",
                  "pm.test(\"Request was rejected\", function () {",
                  "    pm.expect(body.status).to.eql(0);",
                  "});",
                  "",
                  "pm.test(\"Invalid credentials error is returned\", function () {",
                  "    pm.expect(body.status_verbose).to.eql(\"no user credentials\");",
                  "});",
                  "",
                  "pm.test(\"Product was not created or updated\", function () {",
                  "    pm.expect(body.status).to.not.eql(1);",
                  "});",
                  "",
                  "console.log(\"Authentication result:\", body.status_verbose);",
                  "console.log(\"API status:\", body.status);"
                ]
              }
            }
          ],
          "protocolProfileBehavior": {
            "disableCookies": true
          },
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}"
              },
              {
                "key": "Cookie",
                "value": "session=invalid_session_12345"
              }
            ],
            "body": {
              "mode": "formdata",
              "formdata": [
                {
                  "key": "code",
                  "value": "9990000000012",
                  "type": "text"
                },
                {
                  "key": "product_name",
                  "value": "Test Product No Cookie",
                  "type": "text"
                },
                {
                  "key": "brands",
                  "value": "OFF QA Test",
                  "type": "text"
                },
                {
                  "key": "generic_name",
                  "value": "Test food product",
                  "type": "text"
                },
                {
                  "key": "quantity",
                  "value": "100 g",
                  "type": "text"
                },
                {
                  "key": "countries",
                  "value": "Spain",
                  "type": "text"
                },
                {
                  "key": "app_name",
                  "value": "OFF-API-QA",
                  "type": "text"
                },
                {
                  "key": "app_version",
                  "value": "1.0",
                  "type": "text"
                },
                {
                  "key": "app_uuid",
                  "value": "{{app_uuid}}",
                  "type": "text"
                }
              ]
            },
            "url": {
              "raw": "{{base_url}}/cgi/product_jqm2.pl",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "cgi",
                "product_jqm2.pl"
              ]
            }
          },
          "response": []
        },
        {
          "name": "No Cookie session",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Response is JSON\", function () {",
                  "    pm.response.to.be.json;",
                  "});",
                  "",
                  "pm.test(\"Response contains a product object\", function () {",
                  "    const body = pm.response.json();",
                  "    pm.expect(body).to.have.property(\"product\");",
                  "});"
                ]
              }
            }
          ],
          "protocolProfileBehavior": {
            "disableCookies": true
          },
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/3017624010701",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "3017624010701"
              ]
            }
          },
          "response": []
        },
        {
          "name": "No  Basic Auth",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "const body = pm.response.json();",
                  "const product = body.product;",
                  "",
                  "pm.test(\"HTTP 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});",
                  "",
                  "pm.test(\"Public product is accessible without authentication\", function () {",
                  "    pm.expect(product).to.be.an(\"object\");",
                  "});",
                  "",
                  "pm.test(\"Product barcode matches\", function () {",
                  "    pm.expect(product.code).to.eql(\"3017624010701\");",
                  "});",
                  "",
                  "pm.test(\"Product name is present\", function () {",
                  "    pm.expect(product.product_name).to.be.a(\"string\").and.not.empty;",
                  "});"
                ]
              }
            }
          ],
          "protocolProfileBehavior": {
            "disableCookies": true
          },
          "request": {
            "auth": {
              "type": "noauth"
            },
            "method": "GET",
            "header": [
              {
                "key": "User-Agent",
                "value": "{{user_agent}}",
                "$type": "{\"type\":\"\",\"format\":\"\",\"required\":false,\"deprecated\":false,\"default\":\"\",\"enum\":[],\"pattern\":\"\",\"minLength\":\"\",\"maxLength\":\"\",\"minItems\":\"\",\"maxItems\":\"\",\"minimum\":\"\",\"maximum\":\"\",\"uniqueItems\":false}"
              }
            ],
            "url": {
              "raw": "{{base_url}}/api/v3.6/product/3017624010701",
              "host": [
                "{{base_url}}"
              ],
              "path": [
                "api",
                "v3.6",
                "product",
                "3017624010701"
              ]
            }
          },
          "response": []
        }
      ],
      "description": "### Authentication Tests\n\n**Purpose:** Verify how the Open Food Facts API handles authenticated and unauthenticated requests.\n\n**Scope:** 4 test cases covering:\n\n- POST requests without a session cookie\n    \n- POST requests with an invalid session cookie\n    \n- GET requests without personal session authentication\n    \n- GET requests without staging Basic Auth\n    \n\n**Validation:** Requests are validated using Postman scripts, checking HTTP status codes, API response status, authentication error messages and successful access to public product data.\n\n**Environment:** Open Food Facts Staging API.\n\n**Test Type:** Manual API Testing"
    },
    {
      "name": "Error handling",
      "item": []
    },
    {
      "name": "Cookie",
      "request": {
        "auth": {
          "type": "basic",
          "basic": [
            {
              "key": "password",
              "value": "{{password}}",
              "type": "string"
            },
            {
              "key": "username",
              "value": "{{username}}",
              "type": "string"
            }
          ]
        },
        "method": "POST",
        "header": [
          {
            "key": "User-Agent",
            "value": "{{user_agent}}",
            "type": "text"
          }
        ],
        "body": {
          "mode": "urlencoded",
          "urlencoded": [
            {
              "key": "user_id",
              "value": "{{user_id}}",
              "type": "text",
              "uuid": "8bd5aa3e-c738-4121-8cfc-dc4387d33026"
            },
            {
              "key": "password",
              "value": "{{user_pass}}",
              "type": "text",
              "uuid": "3e688707-ec79-4bfb-8f9a-da885a2c1475"
            }
          ]
        },
        "url": {
          "raw": "{{base_url}}/cgi/session.pl",
          "host": [
            "{{base_url}}"
          ],
          "path": [
            "cgi",
            "session.pl"
          ]
        }
      },
      "response": []
    },
    {
      "name": "User Profile",
      "request": {
        "auth": {
          "type": "basic",
          "basic": [
            {
              "key": "password",
              "value": "{{password}}",
              "type": "string"
            },
            {
              "key": "username",
              "value": "{{username}}",
              "type": "string"
            }
          ]
        },
        "method": "GET",
        "header": [
          {
            "key": "User-Agent",
            "value": "{{user_agent}}",
            "type": "text"
          }
        ],
        "url": {
          "raw": "{{base_url}}/cgi/user.pl?type=edit",
          "host": [
            "{{base_url}}"
          ],
          "path": [
            "cgi",
            "user.pl"
          ],
          "query": [
            {
              "key": "type",
              "value": "edit"
            }
          ]
        }
      },
      "response": []
    }
  ],
  "auth": {
    "type": "basic",
    "basic": [
      {
        "key": "password",
        "value": "off",
        "type": "string"
      },
      {
        "key": "username",
        "value": "off",
        "type": "string"
      }
    ]
  },
  "event": [
    {
      "listen": "prerequest",
      "script": {
        "type": "text/javascript",
        "packages": {},
        "requests": {},
        "exec": [
          ""
        ]
      }
    },
    {
      "listen": "test",
      "script": {
        "type": "text/javascript",
        "packages": {},
        "requests": {},
        "exec": [
          "pm.request.headers.remove(\"User-Agent\");",
          "pm.request.headers.add({",
          "    key: \"User-Agent\",",
          "    value: pm.environment.get(\"user_agent\")",
          "});",
          ""
        ]
      }
    }
  ]
}