# # RetentionRuleIn

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID существующего правила (опускается для нового правила) | [optional]
**name** | **string** | Название правила |
**all_repositories** | **bool** | Применять правило ко всем репозиториям реестра |
**repositories** | **string[]** | Список имён репозиториев (пустой, если all_repositories &#x3D; true) |
**keep_last** | **int** | Количество последних образов, которые необходимо сохранить | [optional]
**keep_within** | [**\OpenAPI\Client\Model\RetentionRulePeriod**](RetentionRulePeriod.md) |  | [optional]
**protect_tags** | **string[]** | Список тегов, защищённых от удаления |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
