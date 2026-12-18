# # DailyDeduction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **\DateTime** | Дата операций по московскому времени. |
**amount** | **string** | Общая сумма списаний за день. Пополнения в неё не входят. |
**services** | [**\OpenAPI\Client\Model\DeductionService[]**](DeductionService.md) | Списания за день по убыванию суммы. Если за день были только пополнения, массив пуст. |
**top_ups** | [**\OpenAPI\Client\Model\DeductionTopUp[]**](DeductionTopUp.md) | Пополнения баланса за день, начиная с последнего. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
