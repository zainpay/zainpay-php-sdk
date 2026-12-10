# Changelog

## [3.2.14] - 2026-12-10
## Changes
- added field for selecting paymentChannels in card initialization and if not selected it will automatically select both card and bank transfer

## [3.2.13] - 2026-09-14
## Changes
- fixed total payment collected by merchant function
- added endpoint for getting list of allowed banks for dynamic VA 

## [3.2.12] - 2026-09-09
## Changes
- implemented payment link
- updated card and deposit verification to use v2 link instead of v1

## [3.2.11] - 2026-08-20
## Changes
- added transactions endpoint
- modified RequesTrait and Response to handle jigo responses

## [3.2.10] - 2026-07-27
## Changes
- added endpoints for viewing zainbox profile v2 and zainbox billing config

## [3.2.9] - 2026-06-15
## Changes
- updated transfer endpoint to be using v2 instead of v1

## [3.2.8] - 2026-06-08
## Changes
- added check virtual account balance v2 endpoint

## [3.2.7] - 2025-11-21
## Changes
- added endpoints for notification service subscription
- added request methods that doesnt require auth in RequestTrait
- added endpoints for generating auth token and regenerating of auth keys (secretKey)
- added an endpoint for getting zainbox ISA (internal settlement account)

## [3.2.5] - 2025-06-23
## Changes
- updated zainbox list endpoint to be filtering by status (active or inactive)
- updated update-zainbox endpoint for activating or deactivating zainbox

## [3.2.4] - 2025-05-07
## Changes
- added endpoints for fetching and filtering settlement history for a zainbox

## [3.2.3] - 2024-12-26
## Changes
- placeholder for version 3.2.3

## [3.2.2] - 2024-12-25
## Changes
- updated card txn endpoint to accomodate filtering by email, status and txnRef
- removed endpoint for getting all card txn for a merchant
- updated documentation with the new card txn list response

## [3.2.1] - 2024-03-19
## Changes
- added endpoints for reconciling card and bank deposit

## [3.2.0] - 2024-03-05
## Changes
- updated composer dependency requirement to accomodate php8.1 and php8.2

## [3.0.1] - 2024-01-18
## Changes
- updated virtual account creation payload to accommodate bvn
- updated README 

## [2.0.1] - 2024-01-18
## Changes
- fixed payment collected summary by merchant
- added endpoint for repushing deposit transaction
- added repush deposit event to the documentation

## [2.0.0] - 2024-01-01
## Changes
- added exception handling to allow user to access response object when statusCode is not 200 | OK
- added error message to allow user get error description when the response has no body
- updated Documentation
- updated fund transfer to accomodate callbackUrl

## [1.0.9] - 2023-11-06
## Changes
- added endpoints for getting card txn history by merchant or zainbox

## [1.0.8] - 2023-07-20
## Changes
- added payment channel to the filtering

## [1.0.7] - 2023-07-06
## Changes
- implemented filtering of transactions on txn endpoints

## [1.0.6] - 2023-06-07
## Changes
- updated zainbox creation and updation payload to include allowAutoInternalTransfer

## [1.0.5] - 2023-05-31
## Changes
- added optional parameter of setting count to endpoints for getting transactions list

## [1.0.4] - 2023-05-25
## Changes
- added v2 endpoint for deposit verification

## [1.0.3] - 2023-04-12
## Changes
- changed getData() return type from array to any on Response class

## [1.0.2] - 2023-02-23
## Changes
- fixed typos of all zainBoxCode to ZainboxCode
- added code 21 to the list of hasSucceeded function in Response 

## [1.0.1] - 2023-02-08
## Changes
- added mobileNumber to the virtual account payload and test
-added CHANGELOG.md file
