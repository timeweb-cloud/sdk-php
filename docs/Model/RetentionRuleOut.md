# # RetentionRuleOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID правила |
**registry_id** | **int** | ID реестра контейнеров |
**name** | **string** | Название правила |
**all_repositories** | **bool** | Применять ко всем репозиториям |
**repositories** | **string[]** | Список имён репозиториев |
**keep_last** | **int** | Количество последних сохраняемых образов |
**keep_within** | [**\OpenAPI\Client\Model\RetentionRulePeriod**](RetentionRulePeriod.md) |  |
**protect_tags** | **string[]** | Список тегов, защищённых от удаления |
**created_at** | **\DateTime** | Дата и время создания правила в формате ISO8601 |
**updated_at** | **\DateTime** | Дата и время обновления правила в формате ISO8601 |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
