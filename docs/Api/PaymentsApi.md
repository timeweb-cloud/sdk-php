# OpenAPI\Client\PaymentsApi

All URIs are relative to https://api.timeweb.cloud, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAccountDeductions()**](PaymentsApi.md#getAccountDeductions) | **GET** /api/v1/account/charges | Получение истории списаний |
| [**getFinances()**](PaymentsApi.md#getFinances) | **GET** /api/v1/account/finances | Получение платежной информации |
| [**getServicePrices()**](PaymentsApi.md#getServicePrices) | **GET** /api/v1/account/services/cost | Получение стоимости сервисов |


## `getAccountDeductions()`

```php
getAccountDeductions($date_from, $date_to, $grouping): \OpenAPI\Client\Model\GetAccountDeductions200Response
```

Получение истории списаний

Возвращает списания и пополнения баланса аккаунта по дням. Для запроса нужен доступ к разделу «Финансы».  **История доступна с 1 мая 2026 года.** Если `date_from` раньше этой даты, API вернёт данные с 1 мая. Если `date_to` тоже раньше этой даты, массив `deductions` будет пустым.  Обе даты входят в период. Границы дня определяются по московскому времени (UTC+3). Чтобы получить данные за один день, укажите одинаковые даты. Если `date_to` в будущем, период заканчивается текущим днём.  API возвращает только дни со списаниями или пополнениями. Пагинации нет. При ошибке `too_many_charges` сократите период запроса.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\PaymentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date_from = Fri May 01 00:00:00 UTC 2026; // \DateTime | Начало периода в формате `YYYY-MM-DD`.
$date_to = Sun May 31 00:00:00 UTC 2026; // \DateTime | Конец периода в формате `YYYY-MM-DD`. Дата должна быть не раньше `date_from`.
$grouping = resource; // string | Группировка списаний внутри дня. `service_type` объединяет списания по типу услуги, проекту и типу списания. `resource` дополнительно разделяет их по ресурсам. Если ресурс за день сменил проект, списания по каждому проекту возвращаются отдельно.

try {
    $result = $apiInstance->getAccountDeductions($date_from, $date_to, $grouping);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentsApi->getAccountDeductions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date_from** | **\DateTime**| Начало периода в формате &#x60;YYYY-MM-DD&#x60;. | |
| **date_to** | **\DateTime**| Конец периода в формате &#x60;YYYY-MM-DD&#x60;. Дата должна быть не раньше &#x60;date_from&#x60;. | |
| **grouping** | **string**| Группировка списаний внутри дня. &#x60;service_type&#x60; объединяет списания по типу услуги, проекту и типу списания. &#x60;resource&#x60; дополнительно разделяет их по ресурсам. Если ресурс за день сменил проект, списания по каждому проекту возвращаются отдельно. | [optional] [default to &#39;service_type&#39;] |

### Return type

[**\OpenAPI\Client\Model\GetAccountDeductions200Response**](../Model/GetAccountDeductions200Response.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFinances()`

```php
getFinances(): \OpenAPI\Client\Model\GetFinances200Response
```

Получение платежной информации

Чтобы получить платежную информацию, отправьте GET-запрос на `/api/v1/account/finances`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\PaymentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFinances();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentsApi->getFinances: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\GetFinances200Response**](../Model/GetFinances200Response.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getServicePrices()`

```php
getServicePrices(): \OpenAPI\Client\Model\GetServicePrices200Response
```

Получение стоимости сервисов

Чтобы получить информацию о стоимости всех активных сервисов аккаунта, отправьте GET-запрос на `/api/v1/account/services/cost`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\PaymentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getServicePrices();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PaymentsApi->getServicePrices: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\GetServicePrices200Response**](../Model/GetServicePrices200Response.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
