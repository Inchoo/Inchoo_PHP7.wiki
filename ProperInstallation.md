@mblarsen put it very succintly:

Ensure that the files are in place either by adding the manually or using modman. You can use `modman repair` to verify that files and dirs are linked correctly. 

If using modman ensure symlinks are enabled.

Ensure that the webuser has rights to read all files (also the ones in the modman modules dir if you have one). *THIS WAS THE PROBLEM FOR ME* 

Use `n98-magerun.phar dev:module:list` to verify that `Inchoo_PHP7` is on the list. If it is not try to clean/flush cache first:
`n98-magerun.phar cache:clean && n98-magerun.phar cache:flush`
And if that doesn't work, try to add it: `n98-magerun.phar dev:module:enable Inchoo_PHP7`.

Use `n98-magerun.phar dev:module:rewrite:conflicts` to ensure that this module isn't conflicting with other modules you've installed.

If not check that rewrites are also registered `n98-magerun.phar dev:module:rewrite:list`:

```
| helpers        | core/data                                                        | Inchoo_PHP7_Helper_Data                                                                                                                        |
| models         | core/layout                                                      | Inchoo_PHP7_Model_Layout                                                                                                                       |
| models         | importexport/import_uploader                                     | Inchoo_PHP7_Model_Import_Uploader                                                                                                              |
| models         | importexport/export_entity_product_type_configurable             | Inchoo_PHP7_Model_Export_Entity_Product_Type_Configurable                                                                                      |
| models         | importexport/export_entity_product_type_grouped                  | Inchoo_PHP7_Model_Export_Entity_Product_Type_Grouped                                                                                           |
| models         | importexport/export_entity_product_type_simple                   | Inchoo_PHP7_Model_Export_Entity_Product_Type_Simple                                                                                            |
| models         | importexport/export_entity_customer                              | Inchoo_PHP7_Model_Export_Entity_Customer                                                                                                       |
| models         | catalog/product_link_api_v2                                      | Inchoo_PHP7_Model_Product_Link_Api_V2                                                                                                          |
```