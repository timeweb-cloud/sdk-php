# # DeductionService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_type** | **string** | Тип услуги. Например, &#x60;server&#x60; — облачный сервер, &#x60;ip&#x60; — публичный IP-адрес, &#x60;s3_usage&#x60; — исходящий трафик хранилища S3. |
**service_id** | **string** | Идентификатор ресурса. Возвращается только при &#x60;grouping&#x3D;resource&#x60;. Для разовых списаний и ресурсов, которые не удалось определить, возвращается &#x60;null&#x60;. | [optional]
**name** | **string** | Название ресурса. Возвращается при &#x60;grouping&#x3D;resource&#x60;, если название известно. | [optional]
**parent_resource** | [**\OpenAPI\Client\Model\DeductionServiceParentResource**](DeductionServiceParentResource.md) |  | [optional]
**project** | [**\OpenAPI\Client\Model\DeductionServiceProject**](DeductionServiceProject.md) |  |
**payment_type** | **string** | Тип списания. &#x60;periodical&#x60; — почасовое, &#x60;once&#x60; — разовое. |
**amount** | **string** | Сумма списаний за день для этой группы. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
