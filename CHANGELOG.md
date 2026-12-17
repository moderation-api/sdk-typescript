# Changelog

## 5.8.0 (2026-12-17)

Full Changelog: [v5.7.0...v5.8.0](https://github.com/moderation-api/sdk-typescript/compare/v5.7.0...v5.8.0)

### API changes

- `GET /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `GET /webhooks`: added the new `CONTENT_REJECTED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- webhook `content.allowed` added
- webhook `content.rejected` added
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`

## 5.7.0 (2026-12-14)

Full Changelog: [v5.6.0...v5.7.0](https://github.com/moderation-api/sdk-typescript/compare/v5.6.0...v5.7.0)

### API changes

- webhook `queue_item.new` added
- `POST webhook:author.action`: added the new required request property `data/object/moderator`
- `POST webhook:author.blocked`: added the new required request property `data/object/moderator`
- `POST webhook:author.suspended`: added the new required request property `data/object/moderator`
- `POST webhook:author.unblocked`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.action`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.action`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new optional request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new required request property `data/object/item/severity`

## 5.6.0 (2026-12-02)

Full Changelog: [v5.5.0...v5.6.0](https://github.com/moderation-api/sdk-typescript/compare/v5.5.0...v5.6.0)

### ⚠ Breaking changes

- `POST webhook:campaign.new_brand_name`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.new_website`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.paused`: added the new required request property `data/object/useCases`
- `POST webhook:campaign.resumed`: added the new required request property `data/object/useCases`
- `POST webhook:campaign_cluster.allowed`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.new`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.rejected`: added the new required request property `data/object/campaign/useCases`

### API changes

- `POST webhook:campaign.new_brand_name`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.new_website`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.paused`: removed the request property `data/object/useCase`
- `POST webhook:campaign.resumed`: removed the request property `data/object/useCase`
- `POST webhook:campaign_cluster.allowed`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.new`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.rejected`: removed the request property `data/object/campaign/useCase`
- a breaking change was detected but the version is still `1.1.0`
- `GET /brands`: endpoint added
- `POST /brands`: endpoint added
- `DELETE /brands/{id}`: endpoint added
- `GET /brands/{id}`: endpoint added
- `PUT /brands/{id}`: endpoint added
- `GET /campaigns`: endpoint added
- `POST /campaigns`: endpoint added
- `DELETE /campaigns/{id}`: endpoint added
- `GET /campaigns/{id}`: endpoint added
- `PUT /campaigns/{id}`: endpoint added

## 5.5.0 (2026-11-30)

Full Changelog: [v5.4.0...v5.5.0](https://github.com/moderation-api/sdk-typescript/compare/v5.4.0...v5.5.0)

### API changes

- `GET /webhooks`: added the new `BRAND_BLOCKED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `BRAND_ENABLED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- a breaking change was detected but the version is still `1.1.0`
- webhook `brand.blocked` added
- webhook `brand.enabled` added
- webhook `campaign.new_brand_name` added
- webhook `campaign.new_website` added
- webhook `campaign.paused` added
- webhook `campaign.resumed` added
- webhook `campaign_cluster.allowed` added
- webhook `campaign_cluster.new` added
- webhook `campaign_cluster.rejected` added
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`

## 5.4.0 (2026-11-30)

Full Changelog: [v5.3.0...v5.4.0](https://github.com/moderation-api/sdk-typescript/compare/v5.3.0...v5.4.0)

### API changes

- `GET /actions`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/automation`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/automation`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/policies`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/policies`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/summary`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/summary`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/volumes`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/volumes`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/block`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/suspend`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/unblock`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /channels/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/allow`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/reject`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /feedback`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate`: added the new `brand_block` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_drift` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_paused` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/image`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/text`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /projects/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/api-keys`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/api-keys`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{projectId}/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/items`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/stats`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- a breaking change was detected but the version is still `1.1.0`
- `GET /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `GET /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the new optional request property `casebookRuleEnabled`
- `PUT /channels/{id}`: added the new optional request property `casebookRulePosition`
- `PUT /channels/{id}`: added the new optional request property `ruleDefaultAction`
- `PUT /channels/{id}`: added the new optional request property `ruleEvaluationMode`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdBlock`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdReview`
- `PUT /channels/{id}`: added the new optional request property `severityTriageEnabled`
- `PUT /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /channels/{id}/guidelines`: endpoint added
- `PATCH /channels/{id}/guidelines`: endpoint added
- `GET /channels/{id}/policies`: endpoint added
- `PATCH /channels/{id}/policies`: endpoint added
- `POST /channels/{id}/policies/{policyId}/upgrade`: endpoint added
- `GET /channels/{id}/rules`: endpoint added
- `POST /channels/{id}/rules`: endpoint added
- `GET /channels/{id}/rules/fields`: endpoint added
- `POST /channels/{id}/rules/simulate`: endpoint added
- `GET /channels/{id}/wordlists`: endpoint added
- `PATCH /channels/{id}/wordlists`: endpoint added
- `POST /moderate`: added the new optional request property `campaign`
- `POST /moderate`: added the new `hidden_lookalike` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `POST /moderate`: added the new `leetspeak` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `POST /moderate`: added the optional property `campaign` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRuleEnabled` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRulePosition` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleDefaultAction` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleEvaluationMode` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdBlock` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdReview` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityTriageEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /queue/{id}/items`: added the new enum value `ROBOCALL_DESC` to the `query` request parameter `sort`
- `DELETE /rules/{id}`: endpoint added
- `GET /rules/{id}`: endpoint added
- `PUT /rules/{id}`: endpoint added
- `DELETE /wordlist/{id}`: endpoint added

## 5.3.0 (2026-10-28)

Full Changelog: [v5.2.0...v5.3.0](https://github.com/moderation-api/sdk-typescript/compare/v5.2.0...v5.3.0)

### API changes

- `POST /actions/execute`: added the new optional request property `createCasebookCase`
- `POST /actions/execute`: added the new optional request property `moderator`
- `POST /authors/{id}/block`: endpoint added
- `POST /authors/{id}/suspend`: endpoint added
- `POST /authors/{id}/unblock`: endpoint added
- `POST /content/{id}/allow`: endpoint added
- `POST /content/{id}/reject`: endpoint added

## 5.2.0 (2026-10-26)

Full Changelog: [v5.1.1...v5.2.0](https://github.com/moderation-api/sdk-typescript/compare/v5.1.1...v5.2.0)

### ⚠ Breaking changes

- `GET /authors`: removed the enum value `reportCount` from the `query` request parameter `sortBy`
- `GET /queue/{id}`: the response property `queue/description` became nullable for the status `200`
- `GET /queue/{id}`: removed the required property `queue/filter` from the response with the `200` status
- `GET /queue/{id}/items`: added `subschema #1, subschema #2` to the `data/items/content` response property `anyOf` list for the response status `200`
- `GET /queue/{id}/items`: the response property `data/items/authorId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/labels/items/flagged` became optional for the status `200`
- `GET /queue/{id}/items`: the `data/items/content` response's property `type` changed from `string` to `any` for status `200`
- `POST /queue/{id}/items/{itemId}/resolve`: removed the request body
- `POST /queue/{id}/items/{itemId}/unresolve`: removed the request body
- `GET /queue/{id}/stats`: the response property `topReviewers/items/name` became nullable for the status `200`
- `GET /queue/{id}/stats`: the response property `topReviewers/items/userId` became nullable for the status `200`
- `GET /queue/{id}/stats`: removed the required property `actionStats` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `reviewStats/averageTimeToReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/averageTimePerReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/topActions` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `trends/flaggedContentTrends` from the response with the `200` status

### API changes

- `GET /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /moderate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: deleted the `query` request parameter `contentTypes`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortDirection`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortField`
- a breaking change was detected but the version is still `1.1.0`
- `GET /analytics/authors`: endpoint added
- `GET /analytics/automation`: endpoint added
- `GET /analytics/channels`: endpoint added
- `GET /analytics/policies`: endpoint added
- `GET /analytics/summary`: endpoint added
- `GET /analytics/volumes`: endpoint added
- `POST /feedback`: endpoint added
- `POST /projects/{id}/api-keys`: endpoint added
- `GET /queue`: endpoint added
- `GET /queue/{id}`: the `queue/resolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/totalItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/unresolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: added the required property `queue/isDefault` to the response with the `200` status
- `GET /queue/{id}/items`: added the new optional `query` request parameter `sort`
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/manual` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/matches` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/shadow_flagged` to the response with the `200` status
- `GET /queue/{id}/items`: removed the optional property `data/items/actions` from the response with the `200` status
- `GET /queue/{id}/items`: the response property `data/items/authorId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became required for the status `200`
- `GET /queue/{id}/items`: added the required property `data/items/contentId` to the response with the `200` status
- `GET /queue/{id}/items`: added the required property `data/items/severity` to the response with the `200` status
- `POST /queue/{id}/items/resolve`: endpoint added
- `POST /queue/{id}/items/{itemId}/resolve`: removed the optional property `comment` from the response with the `200` status
- `POST /queue/{id}/items/{itemId}/unresolve`: the `status` response property for the response status `200` was restricted to a list of enum values
- `GET /queue/{id}/stats`: removed the optional property `topReviewers/items/accuracyScore` from the response with the `200` status
- `GET /queue/{id}/stats`: the `reviewStats/totalPending` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `reviewStats/totalReviewed` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `topReviewers/items/reviewCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `trends/dailyReviewCounts/items/count` response's property `type` was narrowed from `number` to `integer` for status `200`
- `POST /wordlist`: endpoint added

## 5.1.1 (2026-10-22)

Full Changelog: [v5.1.0...v5.1.1](https://github.com/moderation-api/sdk-typescript/compare/v5.1.0...v5.1.1)

### Chores

- Update the generated code.

## 5.1.0 (2026-10-22)

Full Changelog: [v5.0.0...v5.1.0](https://github.com/moderation-api/sdk-typescript/compare/v5.0.0...v5.1.0)

### API changes

- Update to the latest API spec.

## 5.0.0 (2026-10-22)

A new major version of the TypeScript SDK. Read the breaking changes before you upgrade.

```bash
npm install @moderation-api/sdk@5
```

### TypeScript-specific changes

- The client is `ModerationApi` (was `ModerationAPI`). It is also the default export, so `import ModerationApi from "@moderation-api/sdk"` keeps working.
- Types moved from `@moderation-api/sdk/resources` to `@moderation-api/sdk/models/operations` (requests and responses), `@moderation-api/sdk/models` (shared types) and `@moderation-api/sdk/models/errors`. Some type names changed, for example `ContentSubmitResponse` is now `SubmitContentResponse`.
- `webhooks.constructEvent(rawBody, signature, secret)` is now `validateWebhook({ request, secret })`, exported from the package root. It accepts a Fetch `Request` or a Node.js request (Express, Next.js Pages Router) and is async.
- Runs on Node.js 18+, Bun, Deno and Cloudflare Workers, as ESM and CommonJS.
### What's new

- **Covers the whole API**, including the management API (`projects`, `channels`), wordlists and the review queue.
- **Automatic pagination.** List methods return an iterator that fetches the next page for you.
- **Clear errors.** One error class per HTTP status (`BadRequestError`, `NotFoundError`, `RateLimitError`, ...). Every error has a specific `code` (for example `invalid_api_key`, `quota_exceeded` or `author_not_found`), a `request_id` and a `doc_url`. See [Errors](https://docs.moderationapi.com/api-reference/errors).
- **Retries** with exponential backoff on `429` and `5xx`, and timeouts per client or per request.
- **Webhook verification** that reads the secret from `MODAPI_WEBHOOK_SECRET`.

### Breaking changes

The SDK is now generated from our OpenAPI spec with a new generator. Most calls keep their names, but check these:

- **List responses** are `{ data, pagination }` instead of a plain array or a resource-specific shape, and list methods take `page` and `pageSize`.
- **Errors** have a new body: `code` is the specific error code, not the HTTP category. The old `data` field is gone.
- **Renamed:** `account.list` is now `account.retrieve`, and `actions.execute.execute` is now `actions.execute`.
- **Removed:** `actions.execute.executeByID` (use `actions.execute` with `actionId` or `actionKey`), `auth.*`, and `content.stream` (see [Real-time voice](https://docs.moderationapi.com/content-moderation/real-time-voice)).
- **Organization keys** work only with `projects` and `channels`; project keys work with everything else. Use one client per key. See the README.

The license is unchanged: Apache-2.0.

## 4.22.0 (2026-09-15)

Full Changelog: [v4.21.0...v4.22.0](https://github.com/moderation-api/sdk-typescript/compare/v4.21.0...v4.22.0)

### Features

* **api:** api update ([5b994f0](https://github.com/moderation-api/sdk-typescript/commit/5b994f08a4586c979329baabd4e5864512d99704))
* **api:** api update ([36f81b4](https://github.com/moderation-api/sdk-typescript/commit/36f81b4352961a2849741d774073136f05a64a0a))

## 4.21.0 (2026-08-28)

Full Changelog: [v4.20.0...v4.21.0](https://github.com/moderation-api/sdk-typescript/compare/v4.20.0...v4.21.0)

### Features

* **api:** api update ([c2f8164](https://github.com/moderation-api/sdk-typescript/commit/c2f816422dd0135823b2ff982aa10b4d9188ef37))

## 4.20.0 (2026-08-27)

Full Changelog: [v4.19.0...v4.20.0](https://github.com/moderation-api/sdk-typescript/compare/v4.19.0...v4.20.0)

### Features

* **api:** api update ([967ea02](https://github.com/moderation-api/sdk-typescript/commit/967ea02bdc16f96dd93f9035c4db77c5f7f9538a))

## 4.19.0 (2026-08-27)

Full Changelog: [v4.18.0...v4.19.0](https://github.com/moderation-api/sdk-typescript/compare/v4.18.0...v4.19.0)

### Features

* **api:** api update ([d007388](https://github.com/moderation-api/sdk-typescript/commit/d00738823f5ef2b0ac9a60d79c080082845822d4))

## 4.18.0 (2026-08-26)

Full Changelog: [v4.17.0...v4.18.0](https://github.com/moderation-api/sdk-typescript/compare/v4.17.0...v4.18.0)

### Features

* **api:** api update ([611a4f2](https://github.com/moderation-api/sdk-typescript/commit/611a4f22b2f4a8ce9a8d721a81561121b2df58b0))

## 4.17.0 (2026-08-25)

Full Changelog: [v4.16.0...v4.17.0](https://github.com/moderation-api/sdk-typescript/compare/v4.16.0...v4.17.0)

### Features

* **api:** api update ([1fc3cce](https://github.com/moderation-api/sdk-typescript/commit/1fc3cce912fccdc62c36ca5bba12bd8b34be7795))

## 4.16.0 (2026-08-21)

Full Changelog: [v4.15.0...v4.16.0](https://github.com/moderation-api/sdk-typescript/compare/v4.15.0...v4.16.0)

### Features

* **api:** api update ([26a65d5](https://github.com/moderation-api/sdk-typescript/commit/26a65d541422fba638b9e7b7c35ac8095ab034db))

## 4.15.0 (2026-08-20)

Full Changelog: [v4.14.0...v4.15.0](https://github.com/moderation-api/sdk-typescript/compare/v4.14.0...v4.15.0)

### Features

* **api:** webhooks and stream ([df47e47](https://github.com/moderation-api/sdk-typescript/commit/df47e479e7e4b652cb38debed815f8c3ae8ea981))

## 4.14.0 (2026-08-14)

Full Changelog: [v4.13.0...v4.14.0](https://github.com/moderation-api/sdk-typescript/compare/v4.13.0...v4.14.0)

### Features

* **api:** api update ([11c2391](https://github.com/moderation-api/sdk-typescript/commit/11c23917c01002210e26a45d76a0f4fc43c770e6))

## 4.13.0 (2026-08-13)

Full Changelog: [v4.12.0...v4.13.0](https://github.com/moderation-api/sdk-typescript/compare/v4.12.0...v4.13.0)

### Features

* **api:** api update ([2123f28](https://github.com/moderation-api/sdk-typescript/commit/2123f280426a4668f89641ce089ad440171a9086))

## 4.12.0 (2026-08-07)

Full Changelog: [v4.11.0...v4.12.0](https://github.com/moderation-api/sdk-typescript/compare/v4.11.0...v4.12.0)

### Features

* **api:** api update ([4ea0ec7](https://github.com/moderation-api/sdk-typescript/commit/4ea0ec731f13361266ba63135946a818ed59b82f))

## 4.11.0 (2026-08-04)

Full Changelog: [v4.10.0...v4.11.0](https://github.com/moderation-api/sdk-typescript/compare/v4.10.0...v4.11.0)

### Features

* **api:** api update ([fd70f81](https://github.com/moderation-api/sdk-typescript/commit/fd70f8118aafbe03f23ebff7429ae0eb2f37c89d))

## 4.10.0 (2026-07-23)

Full Changelog: [v4.9.0...v4.10.0](https://github.com/moderation-api/sdk-typescript/compare/v4.9.0...v4.10.0)

### Features

* **api:** api update ([775afd0](https://github.com/moderation-api/sdk-typescript/commit/775afd0a9cbc3ced65b3e35259990ecdf01e43e8))

## 4.9.0 (2026-07-23)

Full Changelog: [v4.8.0...v4.9.0](https://github.com/moderation-api/sdk-typescript/compare/v4.8.0...v4.9.0)

### Features

* **api:** api update ([50f8f53](https://github.com/moderation-api/sdk-typescript/commit/50f8f53ef27ffe6f2416c642ca4dddf0f6ac84ea))

## 4.8.0 (2026-07-20)

Full Changelog: [v4.7.0...v4.8.0](https://github.com/moderation-api/sdk-typescript/compare/v4.7.0...v4.8.0)

### Features

* **api:** api update ([90cd493](https://github.com/moderation-api/sdk-typescript/commit/90cd49302ba12f0b4a04b979352ff32f6211c630))

## 4.7.0 (2026-07-20)

Full Changelog: [v4.6.0...v4.7.0](https://github.com/moderation-api/sdk-typescript/compare/v4.6.0...v4.7.0)

### Features

* **api:** api update ([583c18d](https://github.com/moderation-api/sdk-typescript/commit/583c18d19b0e55bce9abef85868ea3a5036dbb1d))
* **api:** api update ([6f672f2](https://github.com/moderation-api/sdk-typescript/commit/6f672f2dd3121e600ac481953a10c541bc133250))

## 4.6.0 (2026-07-18)

Full Changelog: [v4.5.1...v4.6.0](https://github.com/moderation-api/sdk-typescript/compare/v4.5.1...v4.6.0)

### Features

* **stlc:** configurable CI runner and private-production-repo support in workflow templates ([de1e8a9](https://github.com/moderation-api/sdk-typescript/commit/de1e8a9392fb0c89995cae229319448850108a3f))

## 4.5.1 (2026-07-11)

Full Changelog: [v4.5.0...v4.5.1](https://github.com/moderation-api/sdk-typescript/compare/v4.5.0...v4.5.1)

### Bug Fixes

* **ci:** bump @arethetypeswrong/cli to ^0.18.0 and run CI workflows on Node 24 ([3dd7ae5](https://github.com/moderation-api/sdk-typescript/commit/3dd7ae545e1a8ce311d7874468456968842df97d))

## 4.5.0 (2026-06-18)

Full Changelog: [v4.4.1...v4.5.0](https://github.com/moderation-api/sdk-typescript/compare/v4.4.1...v4.5.0)

### Features

* **api:** api update ([8873433](https://github.com/moderation-api/sdk-typescript/commit/8873433cd1e8e541ae3b7363b71b7f5a2bf3636b))

## 4.4.1 (2026-06-17)

Full Changelog: [v4.4.0...v4.4.1](https://github.com/moderation-api/sdk-typescript/compare/v4.4.0...v4.4.1)

### Bug Fixes

* **client:** send content-type header for requests with an omitted optional body ([9addaf5](https://github.com/moderation-api/sdk-typescript/commit/9addaf5022954837794748a332601bcade5fd7d2))

## 4.4.0 (2026-06-02)

Full Changelog: [v4.3.0...v4.4.0](https://github.com/moderation-api/sdk-typescript/compare/v4.3.0...v4.4.0)

### Features

* **api:** api update ([3f27be1](https://github.com/moderation-api/sdk-typescript/commit/3f27be13d92b5690ee8c87874b05c59018796da9))

## 4.3.0 (2026-06-02)

Full Changelog: [v4.2.0...v4.3.0](https://github.com/moderation-api/sdk-typescript/compare/v4.2.0...v4.3.0)

### Features

* **api:** api update ([8c2f693](https://github.com/moderation-api/sdk-typescript/commit/8c2f6939e9db7f566f4dbf9b39b7050750750a15))

## 4.2.0 (2026-06-01)

Full Changelog: [v4.1.1...v4.2.0](https://github.com/moderation-api/sdk-typescript/compare/v4.1.1...v4.2.0)

### Features

* **api:** api update ([3e63e9b](https://github.com/moderation-api/sdk-typescript/commit/3e63e9b0cc49dd5c18a47ad1917fd835a9ca6628))
* **api:** api update ([1ffcc3b](https://github.com/moderation-api/sdk-typescript/commit/1ffcc3bc1df790e111b95697dd3a520a0d8d0f97))
* **api:** api update ([cc909b9](https://github.com/moderation-api/sdk-typescript/commit/cc909b999d8790d84b69693d773334f5361e75b5))

## 4.1.1 (2026-05-19)

Full Changelog: [v4.1.0...v4.1.1](https://github.com/moderation-api/sdk-typescript/compare/v4.1.0...v4.1.1)

### Bug Fixes

* **typescript:** upgrade tsc-multi so that it works with Node 26 ([d788796](https://github.com/moderation-api/sdk-typescript/commit/d7887968e58466244b4fc6d120bb925bb4654bfb))


### Chores

* **tests:** remove redundant File import ([ad5cefa](https://github.com/moderation-api/sdk-typescript/commit/ad5cefa8ade6f9da4747bc6a456f7a66e241b71d))

## 4.1.0 (2026-05-08)

Full Changelog: [v4.0.0...v4.1.0](https://github.com/moderation-api/sdk-typescript/compare/v4.0.0...v4.1.0)

### Features

* **api:** api update ([674c72f](https://github.com/moderation-api/sdk-typescript/commit/674c72f07e85eae2f508ebcbbb9bce5951b6c1b6))

## 4.0.0 (2026-05-08)

Full Changelog: [v3.16.0...v4.0.0](https://github.com/moderation-api/sdk-typescript/compare/v3.16.0...v4.0.0)

### ⚠ BREAKING CHANGES

* **webhooks:** WebhookType and WebhookPayload exports removed in favor of WebhookEvent. Event type strings change from SCREAMING_SNAKE (QUEUE_ITEM_ACTION) to dot.notation (queue_item.action). Payload envelope changes from flat (event.item / event.queue / event.action) to wrapped (event.data.object). The QUEUE_ITEM_NEW event no longer exists; five new author.* events are emitted instead.

### Features

* **api:** api update ([3effeec](https://github.com/moderation-api/sdk-typescript/commit/3effeec4ff4be48ac6d8c2e6ecaaaa888e8c95ef))
* **api:** manual updates ([a298af3](https://github.com/moderation-api/sdk-typescript/commit/a298af3d46c5723271f6804b0f5b1e49ce12fa07))
* **webhooks:** switch to generated v2 WebhookEvent types ([#31](https://github.com/moderation-api/sdk-typescript/issues/31)) ([de99ac4](https://github.com/moderation-api/sdk-typescript/commit/de99ac49b6da7ae30350e73476dab66414c22d23))


### Chores

* redact api-key headers in debug logs ([076c3c6](https://github.com/moderation-api/sdk-typescript/commit/076c3c657af867b229740f3226927d95a7453b8c))

## 3.16.0 (2026-05-06)

Full Changelog: [v3.15.0...v3.16.0](https://github.com/moderation-api/sdk-typescript/compare/v3.15.0...v3.16.0)

### Features

* **api:** api update ([dca0645](https://github.com/moderation-api/sdk-typescript/commit/dca06453ca8d742d93910e8632a1ec99255fad7a))

## 3.15.0 (2026-04-29)

Full Changelog: [v3.14.0...v3.15.0](https://github.com/moderation-api/sdk-typescript/compare/v3.14.0...v3.15.0)

### Features

* **api:** api update ([f09ed6a](https://github.com/moderation-api/sdk-typescript/commit/f09ed6abb7093765677d7497f7cc83676d7fe07f))


### Chores

* **format:** run eslint and prettier separately ([2358577](https://github.com/moderation-api/sdk-typescript/commit/2358577402d7d84c9d02df7faf21b2ab2db22a0d))

## 3.14.0 (2026-04-28)

Full Changelog: [v3.13.1...v3.14.0](https://github.com/moderation-api/sdk-typescript/compare/v3.13.1...v3.14.0)

### Features

* support setting headers via env ([af2db72](https://github.com/moderation-api/sdk-typescript/commit/af2db7255cb3210158674b087ed07957f30490db))


### Chores

* **internal:** codegen related update ([c2ec904](https://github.com/moderation-api/sdk-typescript/commit/c2ec9040fdbd065d999b5089f974f42c9b1a0ac3))

## 3.13.1 (2026-04-27)

Full Changelog: [v3.13.0...v3.13.1](https://github.com/moderation-api/sdk-typescript/compare/v3.13.0...v3.13.1)

### Chores

* update SDK settings ([ebd9ee9](https://github.com/moderation-api/sdk-typescript/commit/ebd9ee9dd41d82260caaf891f8078972fd36c2a4))

## 3.13.0 (2026-04-24)

Full Changelog: [v3.12.1...v3.13.0](https://github.com/moderation-api/sdk-typescript/compare/v3.12.1...v3.13.0)

### Features

* **api:** api update ([fd09d48](https://github.com/moderation-api/sdk-typescript/commit/fd09d48abd824b911ad109a54da98d9a983b7c77))


### Chores

* **internal:** codegen related update ([19833a8](https://github.com/moderation-api/sdk-typescript/commit/19833a854de66b0a52a27fda2cbd9695296f171d))
* **internal:** more robust bootstrap script ([2107963](https://github.com/moderation-api/sdk-typescript/commit/2107963ef7f5394e6dcfad63ff23dcb61d665796))
* update SDK settings ([52a362d](https://github.com/moderation-api/sdk-typescript/commit/52a362dac26f31f3d6e12b4bbd22226c0a85c21c))

## 3.12.1 (2026-04-04)

Full Changelog: [v3.12.0...v3.12.1](https://github.com/moderation-api/sdk-typescript/compare/v3.12.0...v3.12.1)

### Chores

* update SDK settings ([4ff7a0f](https://github.com/moderation-api/sdk-typescript/commit/4ff7a0f55d1416ffcd1b47d729f6a4608ba30f6b))

## 3.12.0 (2026-03-31)

Full Changelog: [v3.11.0...v3.12.0](https://github.com/moderation-api/sdk-typescript/compare/v3.11.0...v3.12.0)

### Features

* **api:** api update ([85ebcb3](https://github.com/moderation-api/sdk-typescript/commit/85ebcb3f0774693fd257bc4fbeba709e679851a2))


### Chores

* **ci:** skip lint on metadata-only changes ([8a7f082](https://github.com/moderation-api/sdk-typescript/commit/8a7f08215c7f396abb0b1e92012673ec99bdb44b))
* **internal:** tweak CI branches ([8ea5928](https://github.com/moderation-api/sdk-typescript/commit/8ea5928908f3b5f9feb86a6e72672936e14fe277))
* **internal:** update gitignore ([293a667](https://github.com/moderation-api/sdk-typescript/commit/293a66760ef5eebaa8e7558c74b339aaa38b8988))

## 3.11.0 (2026-03-16)

Full Changelog: [v3.10.1...v3.11.0](https://github.com/moderation-api/sdk-typescript/compare/v3.10.1...v3.11.0)

### Features

* **api:** api update ([da163a0](https://github.com/moderation-api/sdk-typescript/commit/da163a01c2f3e4d08625df81cb66fe055aefcf40))


### Chores

* **internal:** update dependencies to address dependabot vulnerabilities ([4531b71](https://github.com/moderation-api/sdk-typescript/commit/4531b714dc1d2e66181d4fdcb01d83a30ccbc845))

## 3.10.1 (2026-03-07)

Full Changelog: [v3.10.0...v3.10.1](https://github.com/moderation-api/sdk-typescript/compare/v3.10.0...v3.10.1)

### Bug Fixes

* **client:** preserve URL params already embedded in path ([26d93e7](https://github.com/moderation-api/sdk-typescript/commit/26d93e75196f31bcdad42cf1a9c4deef12f3c655))


### Chores

* **ci:** skip uploading artifacts on stainless-internal branches ([8dc36f8](https://github.com/moderation-api/sdk-typescript/commit/8dc36f8527e1890bd8316a90a3bc7d596fe73814))
* **internal:** codegen related update ([2f33e22](https://github.com/moderation-api/sdk-typescript/commit/2f33e2218ccd459a94bfedc3132b4e933a6e4625))

## 3.10.0 (2026-03-03)

Full Changelog: [v3.9.1...v3.10.0](https://github.com/moderation-api/sdk-typescript/compare/v3.9.1...v3.10.0)

### Features

* **api:** api update ([1cca559](https://github.com/moderation-api/sdk-typescript/commit/1cca55994c701afe1832ed3fcf872beb12ff7c85))


### Chores

* **internal:** move stringifyQuery implementation to internal function ([7b4ca4e](https://github.com/moderation-api/sdk-typescript/commit/7b4ca4e410fc7a6624417e94e527971132ea9015))

## 3.9.1 (2026-02-24)

Full Changelog: [v3.9.0...v3.9.1](https://github.com/moderation-api/sdk-typescript/compare/v3.9.0...v3.9.1)

### Bug Fixes

* **docs/contributing:** correct pnpm link command ([4ab2e78](https://github.com/moderation-api/sdk-typescript/commit/4ab2e78bd4ac1a0e3bdbd2048888645313789e23))


### Chores

* **internal:** upgrade pnpm version ([22088ce](https://github.com/moderation-api/sdk-typescript/commit/22088ceda763628dc9060eed8edb23a320631cba))

## 3.9.0 (2026-02-23)

Full Changelog: [v3.8.1...v3.9.0](https://github.com/moderation-api/sdk-typescript/compare/v3.8.1...v3.9.0)

### Features

* **api:** api update ([c26694e](https://github.com/moderation-api/sdk-typescript/commit/c26694e89c2a22c6ecf53d54c33c61cfdbd4d1a6))

## 3.8.1 (2026-02-20)

Full Changelog: [v3.8.0...v3.8.1](https://github.com/moderation-api/sdk-typescript/compare/v3.8.0...v3.8.1)

### Chores

* update mock server docs ([fe6b3f8](https://github.com/moderation-api/sdk-typescript/commit/fe6b3f863b4a50cafcd6ac18835d73ff9845873f))

## 3.8.0 (2026-02-20)

Full Changelog: [v3.7.0...v3.8.0](https://github.com/moderation-api/sdk-typescript/compare/v3.7.0...v3.8.0)

### Features

* **api:** api update ([4742909](https://github.com/moderation-api/sdk-typescript/commit/47429093b8576bf96eee092449ae866ae1821841))


### Chores

* **internal/client:** fix form-urlencoded requests ([c07bcbb](https://github.com/moderation-api/sdk-typescript/commit/c07bcbbe7561c3816adafe4180b50fe6b0515c79))
* **internal:** avoid type checking errors with ts-reset ([673f28f](https://github.com/moderation-api/sdk-typescript/commit/673f28f00d2d48465efd5781bee9eb7ff13a8c9b))
* **internal:** remove mock server code ([e03c0a1](https://github.com/moderation-api/sdk-typescript/commit/e03c0a1210fd74de39e041843533daf75ee2cc64))

## 3.7.0 (2026-02-06)

Full Changelog: [v3.6.2...v3.7.0](https://github.com/moderation-api/sdk-typescript/compare/v3.6.2...v3.7.0)

### Features

* **api:** api update ([3db3b85](https://github.com/moderation-api/sdk-typescript/commit/3db3b850be82ad738e8deaa7f003a4a05638da0d))


### Chores

* **internal:** upgrade pnpm ([9904b8a](https://github.com/moderation-api/sdk-typescript/commit/9904b8ad2131a92a2b3c822f5d8f43075fc58bc3))

## 3.6.2 (2026-02-06)

Full Changelog: [v3.6.1...v3.6.2](https://github.com/moderation-api/sdk-typescript/compare/v3.6.1...v3.6.2)

### Bug Fixes

* **client:** avoid removing abort listener too early ([1d89cb2](https://github.com/moderation-api/sdk-typescript/commit/1d89cb27203faa83ff1709b03d0ec9b44003d510))


### Chores

* **client:** do not parse responses with empty content-length ([532f911](https://github.com/moderation-api/sdk-typescript/commit/532f9110239e90c4230ed122a89756719d588b66))
* **client:** restructure abort controller binding ([78d4ba7](https://github.com/moderation-api/sdk-typescript/commit/78d4ba7ae247a74c4e275db1874249badb11dc02))

## 3.6.1 (2026-02-03)

Full Changelog: [v3.6.0...v3.6.1](https://github.com/moderation-api/sdk-typescript/compare/v3.6.0...v3.6.1)

### Bug Fixes

* **client:** avoid memory leak with abort signals ([16bb0cb](https://github.com/moderation-api/sdk-typescript/commit/16bb0cb77d8f78f97c2bfebd8abc5f31ae90c523))

## 3.6.0 (2026-01-28)

Full Changelog: [v3.5.0...v3.6.0](https://github.com/moderation-api/sdk-typescript/compare/v3.5.0...v3.6.0)

### Features

* **api:** api update ([638f1ba](https://github.com/moderation-api/sdk-typescript/commit/638f1baff43890ab096c141ae97bbc5eb33f8a49))

## 3.5.0 (2026-01-28)

Full Changelog: [v3.4.0...v3.5.0](https://github.com/moderation-api/sdk-typescript/compare/v3.4.0...v3.5.0)

### Features

* **api:** api update ([bbc8fe4](https://github.com/moderation-api/sdk-typescript/commit/bbc8fe417c72f507a2ae1f3503ef5de69b398e98))


### Chores

* **ci:** upgrade `actions/github-script` ([a249d9b](https://github.com/moderation-api/sdk-typescript/commit/a249d9b283168184021dd1d0a25f70a5d6a9a12a))
* **internal:** update `actions/checkout` version ([98a1367](https://github.com/moderation-api/sdk-typescript/commit/98a13678dfdc2e39dfc46b9cadc002aa1c351769))
* **internal:** update lock file ([cc807ab](https://github.com/moderation-api/sdk-typescript/commit/cc807abac5e3838b6ac52f7facbf192eb04c266d))
* **internal:** upgrade babel, qs, js-yaml ([295fc21](https://github.com/moderation-api/sdk-typescript/commit/295fc21f12ee0b0cdbc66378108b6e6141057da6))
* **internal:** upgrade brace-expansion and @babel/helpers ([3b2fd71](https://github.com/moderation-api/sdk-typescript/commit/3b2fd71abc858b2ce07f0711340eb8c72b14e04c))

## 3.4.0 (2026-01-10)

Full Changelog: [v3.3.0...v3.4.0](https://github.com/moderation-api/sdk-typescript/compare/v3.3.0...v3.4.0)

### Features

* **api:** api update ([f718a30](https://github.com/moderation-api/sdk-typescript/commit/f718a30f25777e7b60eb43fdf8624e35c197d840))


### Chores

* break long lines in snippets into multiline ([92f3b55](https://github.com/moderation-api/sdk-typescript/commit/92f3b55a251e534868c57f21389d764e06fc0d14))

## 3.3.0 (2026-01-02)

Full Changelog: [v3.2.0...v3.3.0](https://github.com/moderation-api/sdk-typescript/compare/v3.2.0...v3.3.0)

### Features

* **api:** api update ([bcb896b](https://github.com/moderation-api/sdk-typescript/commit/bcb896b3a9f4231fce398aa20409d7b967581cde))

## 3.2.0 (2025-12-18)

Full Changelog: [v3.1.1...v3.2.0](https://github.com/moderation-api/sdk-typescript/compare/v3.1.1...v3.2.0)

### Features

* **api:** api update ([e103536](https://github.com/moderation-api/sdk-typescript/commit/e10353676695f703133ce3203ae47138ec706f81))

## 3.1.1 (2025-12-09)

Full Changelog: [v3.1.0...v3.1.1](https://github.com/moderation-api/sdk-typescript/compare/v3.1.0...v3.1.1)

### Chores

* **internal:** escape package name in pnpm workspace file ([c94f331](https://github.com/moderation-api/sdk-typescript/commit/c94f3319e525dd0d969e69a2a20639c035562c1e))

## 3.1.0 (2025-12-06)

Full Changelog: [v3.0.1...v3.1.0](https://github.com/moderation-api/sdk-typescript/compare/v3.0.1...v3.1.0)

### Features

* **api:** api update ([6fef6a6](https://github.com/moderation-api/sdk-typescript/commit/6fef6a6f20baf41b9373a495f36c0c02d94be6aa))

## 3.0.1 (2025-12-06)

Full Changelog: [v3.0.0...v3.0.1](https://github.com/moderation-api/sdk-typescript/compare/v3.0.0...v3.0.1)

### Bug Fixes

* expose webhook helpers on client ([ebd635f](https://github.com/moderation-api/sdk-typescript/commit/ebd635f4c29d68966145bbc192f98a64180204c7))
* expose webhooks on client ([b444d76](https://github.com/moderation-api/sdk-typescript/commit/b444d76aaac14c375b71217d588e27a41dc9b119))

## 3.0.0 (2025-12-05)

Full Changelog: [v0.1.0...v3.0.0](https://github.com/moderation-api/sdk-typescript/compare/v0.1.0...v3.0.0)

## 0.1.0 (2025-12-05)

Full Changelog: [v0.0.1...v0.1.0](https://github.com/moderation-api/sdk-typescript/compare/v0.0.1...v0.1.0)

### Features

* **api:** api update ([7bd20e4](https://github.com/moderation-api/sdk-typescript/commit/7bd20e42ff7bc571ecd013eaf10ee2ad25e0d1b1))
* **api:** api update ([ff6a84a](https://github.com/moderation-api/sdk-typescript/commit/ff6a84a85c20d768ea1f03c29e25b0352fe06d2f))
* **api:** api update ([891e56b](https://github.com/moderation-api/sdk-typescript/commit/891e56b6b1ffa15ab069b8da7cb8273f78058477))
* **api:** manual updates ([09d8ad2](https://github.com/moderation-api/sdk-typescript/commit/09d8ad2fb840836343b3fc65091cbf0db4b5b4d6))
* **api:** manual updates ([1b9d189](https://github.com/moderation-api/sdk-typescript/commit/1b9d1896c6b86e7ae0603b25ea1926db1c2f5338))
* **api:** manual updates ([1340a89](https://github.com/moderation-api/sdk-typescript/commit/1340a892869b81bacad6afb1227f037f5a91187c))
* **api:** manual updates ([1882f3b](https://github.com/moderation-api/sdk-typescript/commit/1882f3b0447d526fea5be13cbee39db95540e755))
* **api:** manual updates ([7ca3a0e](https://github.com/moderation-api/sdk-typescript/commit/7ca3a0e11307dfffdb04dcd766ced42ba7759e5c))
* **api:** manual updates ([acfadba](https://github.com/moderation-api/sdk-typescript/commit/acfadbaf925aae76ffb54f0aecfe1379edba07f6))
* **api:** manual updates ([8bc188e](https://github.com/moderation-api/sdk-typescript/commit/8bc188e6684c821b4e9558a3298915ec338e031b))
* **api:** manual updates ([e417812](https://github.com/moderation-api/sdk-typescript/commit/e4178126fec57e54c58a36651777510947b876b7))
* **api:** manual updates ([c324495](https://github.com/moderation-api/sdk-typescript/commit/c324495083594c2de34a36d1d48a284090894d53))
* **api:** manual updates ([4a4bf70](https://github.com/moderation-api/sdk-typescript/commit/4a4bf7017051261e76b0dfb5ac61c21f09e06bf2))
* **api:** removed deprecated moderate endpoints ([807b227](https://github.com/moderation-api/sdk-typescript/commit/807b2277c428e602245efcb343c5b5775b317d0c))
* webhooks ([5070bfc](https://github.com/moderation-api/sdk-typescript/commit/5070bfc6c83d2642cbc55a8f8fa890a1304c32fd))


### Bug Fixes

* ts issue in example ([795d694](https://github.com/moderation-api/sdk-typescript/commit/795d694aa4a41a3f457e9ec059bed5af3716c8f6))


### Chores

* **client:** fix logger property type ([b81a48a](https://github.com/moderation-api/sdk-typescript/commit/b81a48a13c61ffcba2d9d7af65cddba3963a7a0c))
* configure new SDK language ([a78ef9f](https://github.com/moderation-api/sdk-typescript/commit/a78ef9fccea4332db449a1bbba76a6cdf9aeb3c2))
* configure new SDK language ([2ab5a5c](https://github.com/moderation-api/sdk-typescript/commit/2ab5a5caaefe864242d39c4161f68700fbcca8e1))
* **internal:** upgrade eslint ([3e98b33](https://github.com/moderation-api/sdk-typescript/commit/3e98b33fdfaa3d6c6bc0ff501430de0f9042aa48))
* update SDK settings ([f9fb9a8](https://github.com/moderation-api/sdk-typescript/commit/f9fb9a8ccb4cb7cb1f233fd0287cf1856edc82a1))
* update SDK settings ([01c9a9c](https://github.com/moderation-api/sdk-typescript/commit/01c9a9c9fee0cdac82037903aa90dc16cfe7ca7a))


### Documentation

* instantion examples ([86afff0](https://github.com/moderation-api/sdk-typescript/commit/86afff0d16a98ef3edeb5013ebab73adb889839a))
* more examples and information ([fe6c864](https://github.com/moderation-api/sdk-typescript/commit/fe6c864ad21bd16131f01431cf541c2cd3a5ecfe))
* title ([2ec75c9](https://github.com/moderation-api/sdk-typescript/commit/2ec75c94e7b2b4a17ffa84dc08598bbd216461bf))
