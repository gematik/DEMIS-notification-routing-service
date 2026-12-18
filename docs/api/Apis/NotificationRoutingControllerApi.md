# NotificationRoutingControllerApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**determineRuleBasedRouting**](NotificationRoutingControllerApi.md#determineRuleBasedRouting) | **POST** /routing/v2 |  |


<a name="determineRuleBasedRouting"></a>
# **determineRuleBasedRouting**
> RuleBasedRouteDTO determineRuleBasedRouting(isTestUser, testUserID, body)



### Parameters

|Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **isTestUser** | **Boolean**|  | [default to null] |
| **testUserID** | **String**|  | [default to null] |
| **body** | **String**|  | |

### Return type

[**RuleBasedRouteDTO**](../Models/RuleBasedRouteDTO.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

