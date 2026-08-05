# Contractors Resource

The Contractors resource provides full CRUD operations for managing contractors in your Simpro environment, plus bulk operations and nested resources (timesheets, licences, custom fields, and attachments). This document also covers the related Contractor Invoices and Contractor Jobs resources.

## Listing Contractors

### Basic List

Returns all contractors with pagination support. The list returns `ContractorListItem` objects with minimal fields:

```php
$contractors = $connector->contractors(companyId: 0)->list();

foreach ($contractors->items() as $contractor) {
    echo "{$contractor->id}: {$contractor->name}\n";
}
```

**Note:** For full contractor details (address, contacts, banking, rates, etc.), use `listDetailed()` below or `get()` to retrieve individual contractors by ID.

### List Contractors with Full Details

Returns all contractors with all available columns in a single request, avoiding N+1 queries:

```php
$contractors = $connector->contractors(companyId: 0)->listDetailed();

foreach ($contractors->items() as $contractor) {
    echo "{$contractor->id}: {$contractor->name}\n";

    if ($contractor->address) {
        echo "  City: {$contractor->address->city}\n";
    }

    if ($contractor->primaryContact) {
        echo "  Email: {$contractor->primaryContact->email}\n";
    }

    foreach ($contractor->assignedCostCenters ?? [] as $costCenter) {
        echo "  Cost Center: {$costCenter->name}\n";
    }

    foreach ($contractor->customFields ?? [] as $field) {
        echo "  {$field->name}: {$field->value}\n";
    }
}
```

**Note:** This method requests all available columns from the API, returning `Contractor` objects with full nested data including Address, PrimaryContact, EmergencyContact, AccountSetup, UserProfile, AssignedCostCenters, Zones, Licences, CustomFields, Banking, and Rates. Use this when you need full details for multiple contractors to avoid making individual `get()` calls.

### Filtering Contractors

Use the fluent search API or array-based filters:

#### Fluent Search API (Recommended)

```php
use Simpro\PhpSdk\Simpro\Query\Search;

// Search by name
$contractors = $connector->contractors(companyId: 0)->list()
    ->search(Search::make()->column('Name')->find('Bright Spark'))
    ->items();

// Multiple criteria
$contractors = $connector->contractors(companyId: 0)->list()
    ->search([
        Search::make()->column('Name')->find('Electrical'),
        Search::make()->column('Archived')->equals(false),
    ])
    ->matchAll()
    ->orderBy('Name')
    ->items();
```

#### Array-Based Syntax

```php
// Search by name
$contractors = $connector->contractors(companyId: 0)->list(['Name' => '%25Bright%25']);

// Order by name
$contractors = $connector->contractors(companyId: 0)->list(['orderby' => 'Name']);
```

### Ordering Results

```php
// Order by name ascending
$contractors = $connector->contractors(companyId: 0)->list()
    ->orderBy('Name')
    ->items();

// Order by name descending
$contractors = $connector->contractors(companyId: 0)->list()
    ->orderByDesc('Name')
    ->items();

// Order by ID
$contractors = $connector->contractors(companyId: 0)->list()
    ->orderBy('ID')
    ->items();
```

## Getting a Single Contractor

### Get by ID

Returns complete information for a specific contractor:

```php
$contractor = $connector->contractors(companyId: 0)->get(contractorId: 123);

return [
    'id' => $contractor->id,
    'name' => $contractor->name,
    'position' => $contractor->position,
    'dateOfHire' => $contractor->dateOfHire,
    'address' => $contractor->address,
    'primaryContact' => $contractor->primaryContact,
    'archived' => $contractor->archived,
];
```

### Get with Specific Columns

Optionally specify which columns to return:

```php
$contractor = $connector->contractors(companyId: 0)->get(contractorId: 123, columns: ['ID', 'Name', 'Address', 'PrimaryContact']);
```

## Creating a Contractor

Create a new contractor with the required fields:

```php
$contractorId = $connector->contractors(companyId: 0)->create(data: [
    'GivenName' => 'Peter',
    'FamilyName' => 'Smith',
]);

echo "Created contractor with ID: {$contractorId}\n";
```

### Create with All Details

```php
$contractorId = $connector->contractors(companyId: 0)->create(data: [
    'GivenName' => 'Jane',
    'FamilyName' => 'Doe',
    'Position' => 'Electrician',
    'DateOfHire' => '2024-01-15',
    'Address' => [
        'Address' => '123 Trade Street',
        'City' => 'Brisbane',
        'State' => 'QLD',
        'PostalCode' => '4000',
        'Country' => 'Australia',
    ],
    'PrimaryContact' => [
        'Email' => 'jane.doe@example.com',
        'WorkPhone' => '+61 7 1234 5678',
        'CellPhone' => '+61 400 123 456',
    ],
]);
```

## Updating a Contractor

Update an existing contractor:

```php
$response = $connector->contractors(companyId: 0)->update(contractorId: 123, data: [
    'Position' => 'Senior Electrician',
]);

if ($response->successful()) {
    echo "Contractor updated successfully\n";
}
```

### Archive a Contractor

```php
$response = $connector->contractors(companyId: 0)->update(contractorId: 123, data: [
    'Archived' => true,
]);

echo "Contractor archived\n";
```

## Deleting a Contractor

Delete a contractor permanently:

```php
$response = $connector->contractors(companyId: 0)->delete(contractorId: 123);

if ($response->successful()) {
    echo "Contractor deleted successfully\n";
}
```

**Note:** Consider archiving contractors instead of deleting them to preserve historical data and relationships with jobs and invoices.

## Bulk Operations

Create, update, or delete multiple contractors in a single request:

```php
// Bulk create
$response = $connector->contractors(companyId: 0)->bulkCreate([
    ['GivenName' => 'Peter', 'FamilyName' => 'Smith'],
    ['GivenName' => 'Michael', 'FamilyName' => 'Dickson'],
]);

$ids = $response->resourceIds(); // [1882, 1883]

// Bulk update (each item must include an 'ID' key)
$response = $connector->contractors(companyId: 0)->bulkUpdate([
    ['ID' => 1884, 'GivenName' => 'Pete'],
    ['ID' => 1885, 'GivenName' => 'Mike'],
]);

if ($response->allSuccessful()) {
    echo "All contractors updated\n";
}

// Bulk delete
$messages = $connector->contractors(companyId: 0)->bulkDelete([210787, 210788, 210789]);
```

`bulkCreate()` and `bulkUpdate()` return a `BulkResponse`; `bulkDelete()` returns an array of result messages. See [BulkResponse](#bulkresponse) below.

## Response Structures

### ContractorListItem (List Response)

Lightweight object returned by `list()`. Contains only minimal fields:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contractor ID |
| `name` | `string` | Full name |

**Note:** For full contractor details, use `listDetailed()` for bulk retrieval or `get()` for individual contractors.

### Contractor (Detailed Response)

Complete contractor object returned by `get()` and `listDetailed()`:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contractor ID |
| `name` | `string` | Full name |
| `position` | `?string` | Job position |
| `availability` | `?array<string>` | Availability data |
| `address` | `?ContractorAddress` | Address details |
| `dateOfHire` | `?string` | Hire date |
| `dateOfBirth` | `?string` | Date of birth |
| `primaryContact` | `?ContractorPrimaryContact` | Primary contact details |
| `emergencyContact` | `?ContractorEmergencyContact` | Emergency contact details |
| `accountSetup` | `?ContractorAccountSetup` | Account setup (username, security groups) |
| `userProfile` | `?ContractorUserProfile` | User profile flags |
| `dateCreated` | `?DateTimeImmutable` | Creation date |
| `dateModified` | `?DateTimeImmutable` | Last modification date |
| `archived` | `?bool` | Whether contractor is archived |
| `assignedCostCenters` | `?array<Reference>` | Assigned cost centers |
| `zones` | `?array<Reference>` | Assigned zones |
| `defaultZone` | `?Reference` | Default zone |
| `defaultCompany` | `?Reference` | Default company |
| `licences` | `?array<Reference>` | Licence references |
| `customFields` | `?array<CustomField>` | Custom field values |
| `ein` | `?string` | EIN (US tax ID) |
| `maskedSSN` | `?string` | Masked SSN |
| `companyNumber` | `?string` | Company number |
| `contactName` | `?string` | Contact name |
| `currency` | `?string` | Currency code |
| `banking` | `?ContractorBanking` | Banking details |
| `rates` | `?ContractorRates` | Pay rates and tax code |
| `displayOrder` | `?int` | Display order |

### Nested Objects

**ContractorAddress:**
| Property | Type | Description |
|----------|------|-------------|
| `address` | `string` | Street address |
| `city` | `string` | City |
| `state` | `string` | State/province |
| `postalCode` | `string` | Postal/ZIP code |
| `country` | `string` | Country |

**ContractorPrimaryContact:**
| Property | Type | Description |
|----------|------|-------------|
| `email` | `?string` | Email address |
| `secondaryEmail` | `?string` | Secondary email address |
| `workPhone` | `?string` | Work phone |
| `extension` | `?string` | Phone extension |
| `cellPhone` | `?string` | Mobile phone |
| `fax` | `?string` | Fax number |
| `preferredNotificationMethod` | `?string` | Preferred notification method |

**ContractorEmergencyContact:**
| Property | Type | Description |
|----------|------|-------------|
| `name` | `?string` | Contact name |
| `relationship` | `?string` | Relationship to contractor |
| `workPhone` | `?string` | Work phone |
| `cellPhone` | `?string` | Mobile phone |
| `altPhone` | `?string` | Alternative phone |
| `address` | `?string` | Address |

**ContractorAccountSetup:**
| Property | Type | Description |
|----------|------|-------------|
| `username` | `?string` | Username |
| `isMobility` | `?bool` | Whether mobility access is enabled |
| `securityGroup` | `?Reference` | Security group |
| `mobileSecurityGroup` | `?Reference` | Mobile security group |

**ContractorUserProfile:**
| Property | Type | Description |
|----------|------|-------------|
| `isSalesperson` | `?bool` | Salesperson flag |
| `isProjectManager` | `?bool` | Project manager flag |
| `storageDevice` | `?Reference` | Storage device |
| `preferredLanguage` | `?string` | Preferred language |

**ContractorBanking:**
| Property | Type | Description |
|----------|------|-------------|
| `accountName` | `?string` | Account name |
| `routingNo` | `?string` | Routing/BSB number |
| `accountNo` | `?string` | Account number |
| `paymentTermId` | `?int` | Payment terms ID |
| `paymentTerms` | `?ContractorPaymentTerms` | Payment terms |

**ContractorPaymentTerms:**
| Property | Type | Description |
|----------|------|-------------|
| `days` | `?int` | Number of days |
| `type` | `?string` | Terms type (e.g. Invoice) |

**ContractorRates:**
| Property | Type | Description |
|----------|------|-------------|
| `payRate` | `?float` | Pay rate |
| `employmentCost` | `?float` | Employment cost |
| `overhead` | `?float` | Overhead |
| `taxCode` | `?ContractorTaxCode` | Tax code |

**ContractorTaxCode:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `?int` | Tax code ID |
| `code` | `?string` | Tax code |
| `type` | `?string` | Tax type |
| `rate` | `?float` | Tax rate |

**Reference:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Referenced entity ID |
| `name` | `?string` | Referenced entity name |

**CustomField:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Custom field ID |
| `name` | `string` | Field name |
| `type` | `?string` | Field type |
| `isMandatory` | `?bool` | Whether the field is mandatory |
| `listItems` | `?array<string>` | Available options for list fields |
| `value` | `mixed` | Current value |

### BulkResponse

Returned by `bulkCreate()` and `bulkUpdate()`:

| Property / Method | Type | Description |
|-------------------|------|-------------|
| `items` | `array<BulkResponseItem>` | Per-item results |
| `resourceIds()` | `array<int, int\|string>` | IDs of affected resources |
| `allSuccessful()` | `bool` | True when every item succeeded |
| `failures()` | `array<BulkResponseItem>` | Only the failed items |

Each `BulkResponseItem` exposes `status`, `batchId`, `resourceId`, `location`, `body`, and an `isSuccessful()` helper.

## Examples

### List All Active Contractors

```php
$contractors = $connector->contractors(companyId: 0)->list()
    ->where('Archived', '=', false)
    ->orderBy('Name')
    ->all();

foreach ($contractors as $contractor) {
    echo "{$contractor->id}: {$contractor->name}\n";
}
```

### Build Contractor Dropdown

```php
$contractors = $connector->contractors(companyId: 0)->list()
    ->orderBy('Name')
    ->all();

$options = [];
foreach ($contractors as $contractor) {
    $options[] = [
        'value' => $contractor->id,
        'label' => $contractor->name,
    ];
}

return $options;
```

### Export Contractors with Banking Details

```php
$contractors = $connector->contractors(companyId: 0)->listDetailed()->all();

$export = [];
foreach ($contractors as $contractor) {
    $export[] = [
        'ID' => $contractor->id,
        'Name' => $contractor->name,
        'Email' => $contractor->primaryContact?->email,
        'City' => $contractor->address?->city,
        'AccountName' => $contractor->banking?->accountName,
        'PayRate' => $contractor->rates?->payRate,
        'Archived' => $contractor->archived ? 'Yes' : 'No',
    ];
}

return $export;
```

## Nested Resources

Contractors have several nested resources accessible via the `contractor()` scope method:

```php
$scope = $connector->contractors(companyId: 0)->contractor(contractorId: 123);
```

### Timesheets

List timesheets for a contractor (read-only):

```php
$timesheets = $connector->contractors(0)->contractor(123)->timesheets()->list()->all();

foreach ($timesheets as $timesheet) {
    echo "{$timesheet->id}: {$timesheet->date}\n";
}
```

### Custom Fields

Manage custom field values for a contractor:

```php
// List all custom fields
$fields = $connector->contractors(0)->contractor(123)->customFields()->list()->all();

// Get a specific custom field
$field = $connector->contractors(0)->contractor(123)->customFields()->get(1);

// Update a custom field value
$connector->contractors(0)->contractor(123)->customFields()->update(1, [
    'Value' => 'New Value',
]);
```

### Licences

Full CRUD operations on contractor licences, plus bulk operations:

```php
// List licences
$licences = $connector->contractors(0)->contractor(123)->licences()->list()->all();

// Get a specific licence
$licence = $connector->contractors(0)->contractor(123)->licences()->get(456);

// Create a licence
$licenceId = $connector->contractors(0)->contractor(123)->licences()->create([
    'Name' => 'Electrical Licence',
    'LicenceNo' => 'EL-12345',
    'ExpiryDate' => '2027-01-01',
]);

// Update a licence
$connector->contractors(0)->contractor(123)->licences()->update(456, [
    'ExpiryDate' => '2028-01-01',
]);

// Delete a licence
$connector->contractors(0)->contractor(123)->licences()->delete(456);

// Bulk create licences
$response = $connector->contractors(0)->contractor(123)->licences()->bulkCreate([
    ['Name' => 'Electrical Licence', 'LicenceNo' => 'EL-12345'],
    ['Name' => 'Plumbing Licence', 'LicenceNo' => 'PL-67890'],
]);

// Bulk update licences (each item must include an 'ID' key)
$response = $connector->contractors(0)->contractor(123)->licences()->bulkUpdate([
    ['ID' => 456, 'ExpiryDate' => '2028-01-01'],
    ['ID' => 457, 'ExpiryDate' => '2029-01-01'],
]);

// Bulk delete licences
$messages = $connector->contractors(0)->contractor(123)->licences()->bulkDelete([456, 457]);
```

#### Licence Attachment Files

Manage file attachments on a specific licence:

```php
$scope = $connector->contractors(0)->contractor(123)->licence(456);

// List attachments
$files = $scope->attachmentFiles()->list()->all();

// Get a specific file
$file = $scope->attachmentFiles()->get(789);

// Create an attachment
$fileId = $scope->attachmentFiles()->create([...]);

// Update an attachment
$scope->attachmentFiles()->update(789, [...]);

// Delete an attachment
$scope->attachmentFiles()->delete(789);

// Bulk create attachments
$response = $scope->attachmentFiles()->bulkCreate([
    [...],
    [...],
]);

// Bulk update attachments (each item must include an 'ID' key)
$response = $scope->attachmentFiles()->bulkUpdate([
    ['ID' => 789, ...],
]);

// Bulk delete attachments
$messages = $scope->attachmentFiles()->bulkDelete([789, 790]);
```

### Attachment Folders

Manage attachment folders for a contractor, including bulk operations:

```php
// List folders
$folders = $connector->contractors(0)->contractor(123)->attachmentFolders()->list()->all();

// Get a specific folder
$folder = $connector->contractors(0)->contractor(123)->attachmentFolders()->get(10);

// Create a folder
$folderId = $connector->contractors(0)->contractor(123)->attachmentFolders()->create([
    'Name' => 'Certifications',
]);

// Update a folder
$connector->contractors(0)->contractor(123)->attachmentFolders()->update(10, [
    'Name' => 'Updated Folder Name',
]);

// Delete a folder
$connector->contractors(0)->contractor(123)->attachmentFolders()->delete(10);

// Bulk create folders
$response = $connector->contractors(0)->contractor(123)->attachmentFolders()->bulkCreate([
    ['Name' => 'Certifications'],
    ['Name' => 'Insurance'],
]);

// Bulk update folders (each item must include an 'ID' key)
$response = $connector->contractors(0)->contractor(123)->attachmentFolders()->bulkUpdate([
    ['ID' => 10, 'Name' => 'Updated Folder Name'],
]);

// Bulk delete folders
$messages = $connector->contractors(0)->contractor(123)->attachmentFolders()->bulkDelete([10, 11]);
```

### Attachment Files

Manage file attachments for a contractor, including bulk operations:

```php
// List files
$files = $connector->contractors(0)->contractor(123)->attachmentFiles()->list()->all();

// Get a specific file
$file = $connector->contractors(0)->contractor(123)->attachmentFiles()->get(789);

// Create a file
$fileId = $connector->contractors(0)->contractor(123)->attachmentFiles()->create([...]);

// Update a file
$connector->contractors(0)->contractor(123)->attachmentFiles()->update(789, [...]);

// Delete a file
$connector->contractors(0)->contractor(123)->attachmentFiles()->delete(789);

// Bulk create files
$response = $connector->contractors(0)->contractor(123)->attachmentFiles()->bulkCreate([
    [...],
    [...],
]);

// Bulk update files (each item must include an 'ID' key)
$response = $connector->contractors(0)->contractor(123)->attachmentFiles()->bulkUpdate([
    ['ID' => 789, ...],
]);

// Bulk delete files
$messages = $connector->contractors(0)->contractor(123)->attachmentFiles()->bulkDelete([789, 790]);
```

### Nested Resources Summary

| Resource | List | Get | Create | Update | Delete | Bulk |
|----------|------|-----|--------|--------|--------|------|
| Timesheets | ✓ | | | | | |
| Custom Fields | ✓ | ✓ | | ✓ | | |
| Licences | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Licence Attachments | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Attachment Folders | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Attachment Files | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## Contractor Invoices

The Contractor Invoices resource provides full CRUD operations for invoices issued by contractors, plus nested resources for attachments and custom fields.

### Listing Contractor Invoices

```php
// Basic list (returns ContractorInvoiceListItem objects)
$invoices = $connector->contractorInvoices(companyId: 0)->list();

foreach ($invoices->items() as $invoice) {
    echo "{$invoice->id}: {$invoice->invoiceNo}\n";
}

// Detailed list (returns full ContractorInvoice objects in a single request)
$invoices = $connector->contractorInvoices(companyId: 0)->listDetailed();

foreach ($invoices->items() as $invoice) {
    echo "{$invoice->invoiceNo} ({$invoice->currency})\n";
    echo "  Issued: {$invoice->dateIssued?->format('Y-m-d')}\n";
    echo "  Total: {$invoice->total?->incTax}\n";

    foreach ($invoice->costCenters as $costCenter) {
        echo "  Cost Center: {$costCenter->costCenter?->name}\n";
    }
}
```

Both methods support the same fluent search, filtering, and ordering API as the Contractors list:

```php
$invoices = $connector->contractorInvoices(companyId: 0)->list()
    ->where('InvoiceNo', 'like', 'INV-')
    ->orderByDesc('ID')
    ->items();
```

### Getting a Single Contractor Invoice

```php
$invoice = $connector->contractorInvoices(companyId: 0)->get(contractorInvoiceId: 123);

echo "Invoice: {$invoice->invoiceNo}\n";
echo "Contractor: {$invoice->contractor?->name}\n";
echo "Ex Tax: {$invoice->total?->exTax}\n";
echo "Inc Tax: {$invoice->total?->incTax}\n";
```

Optionally specify which columns to return:

```php
$invoice = $connector->contractorInvoices(companyId: 0)->get(contractorInvoiceId: 123, columns: ['ID', 'InvoiceNo', 'Total']);
```

### Creating a Contractor Invoice

```php
$invoiceId = $connector->contractorInvoices(companyId: 0)->create(data: [
    'Contractor' => ['ID' => 4285],
    'InvoiceNo' => 'INV-001',
    'DateIssued' => '2024-06-01',
    'DueDate' => '2024-07-01',
]);

echo "Created contractor invoice with ID: {$invoiceId}\n";
```

### Updating a Contractor Invoice

```php
$response = $connector->contractorInvoices(companyId: 0)->update(contractorInvoiceId: 123, data: [
    'Notes' => 'Updated notes',
    'DueDate' => '2024-07-15',
]);

if ($response->successful()) {
    echo "Contractor invoice updated successfully\n";
}
```

### Deleting a Contractor Invoice

```php
$response = $connector->contractorInvoices(companyId: 0)->delete(contractorInvoiceId: 123);

if ($response->successful()) {
    echo "Contractor invoice deleted successfully\n";
}
```

### Contractor Invoice Response Structures

#### ContractorInvoiceListItem (List Response)

Lightweight object returned by `list()`:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contractor invoice ID |
| `contractorJobs` | `array<int>` | Related contractor job IDs |
| `invoiceNo` | `?string` | Invoice number |

#### ContractorInvoice (Detailed Response)

Complete contractor invoice object returned by `get()` and `listDetailed()`:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contractor invoice ID |
| `contractorJobs` | `array<int>` | Related contractor job IDs |
| `contractor` | `?ContractorInvoiceContractor` | Contractor details |
| `invoiceNo` | `?string` | Invoice number |
| `dateIssued` | `?DateTimeImmutable` | Date issued |
| `dueDate` | `?DateTimeImmutable` | Due date |
| `datePaid` | `?DateTimeImmutable` | Date paid |
| `currency` | `?string` | Currency code |
| `exchangeRate` | `?float` | Exchange rate |
| `category` | `?Reference` | Invoice category |
| `notes` | `?string` | Notes |
| `costCenters` | `array<ContractorInvoiceCostCenter>` | Cost center breakdowns |
| `retentions` | `array<ContractorInvoiceRetention>` | Retention amounts |
| `variances` | `array<ContractorInvoiceVariance>` | Variance amounts |
| `total` | `?ContractorInvoiceTotal` | Invoice totals |
| `customFields` | `array` | Custom field values |
| `dateModified` | `?DateTimeImmutable` | Last modification date |
| `cisDeduction` | `?float` | CIS deduction |
| `rctDeduction` | `?float` | RCT deduction |

#### Nested Objects

**ContractorInvoiceContractor:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contractor ID |
| `name` | `?string` | Contractor name |
| `address` | `?ContractorInvoiceContractorAddress` | Address (address, city, state, postalCode, country) |
| `primaryContact` | `?ContractorInvoiceContractorContact` | Primary contact (email, secondaryEmail, workPhone, extension, cellPhone, fax, preferredNotificationMethod) |
| `contactName` | `?string` | Contact name |
| `banking` | `?ContractorInvoiceContractorBanking` | Banking (accountName, routingNo, accountNo, paymentTermId, paymentTerms) |

**ContractorInvoiceCostCenter:**
| Property | Type | Description |
|----------|------|-------------|
| `contractorJob` | `?int` | Contractor job ID |
| `costCenter` | `?Reference` | Cost center |
| `description` | `?string` | Description |
| `jobNo` | `?string` | Job number |
| `material` | `?ContractorInvoiceTotal` | Material totals |
| `labour` | `?ContractorInvoiceTotal` | Labour totals |
| `lineTotal` | `?ContractorInvoiceTotal` | Line total |
| `total` | `?ContractorInvoiceTotal` | Total |
| `invoiced` | `?ContractorInvoiceTotal` | Invoiced amount |
| `complete` | `bool` | Whether the cost center is complete |
| `taxCode` | `?TaxCodeReference` | Tax code |
| `businessGroup` | `?Reference` | Business group |

**ContractorInvoiceRetention:**
| Property | Type | Description |
|----------|------|-------------|
| `contractorJob` | `?int` | Contractor job ID |
| `lineTotal` | `?ContractorInvoiceTotal` | Line total |
| `taxCode` | `?TaxCodeReference` | Tax code |

**ContractorInvoiceVariance:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `?int` | Variance ID |
| `costCenter` | `?Reference` | Cost center |
| `lineTotal` | `?ContractorInvoiceTotal` | Line total |
| `taxCode` | `?TaxCodeReference` | Tax code |
| `businessGroup` | `?Reference` | Business group |

**ContractorInvoiceTotal:**
| Property | Type | Description |
|----------|------|-------------|
| `exTax` | `?float` | Total excluding tax |
| `incTax` | `?float` | Total including tax |

**TaxCodeReference:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Tax code ID |
| `code` | `?string` | Tax code |
| `rate` | `?float` | Tax rate |

### Contractor Invoice Nested Resources

Contractor invoices have nested resources accessible via the `contractorInvoice()` scope method:

```php
$scope = $connector->contractorInvoices(companyId: 0)->contractorInvoice(contractorInvoiceId: 123);
```

#### Attachment Files

```php
// List files
$files = $connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFiles()->list()->all();

// Get a specific file
$file = $connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFiles()->get(789);

// Create a file
$fileId = $connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFiles()->create([...]);

// Update a file
$connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFiles()->update(789, [...]);

// Delete a file
$connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFiles()->delete(789);
```

#### Attachment Folders

```php
// List folders
$folders = $connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFolders()->list()->all();

// Get a specific folder
$folder = $connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFolders()->get(10);

// Create a folder
$folderId = $connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFolders()->create([
    'Name' => 'Supporting Documents',
]);

// Update a folder
$connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFolders()->update(10, [
    'Name' => 'Updated Folder Name',
]);

// Delete a folder
$connector->contractorInvoices(0)->contractorInvoice(123)->attachmentFolders()->delete(10);
```

#### Custom Fields

Supports read and update operations only. Create and delete operations are not supported:

```php
// List all custom fields
$fields = $connector->contractorInvoices(0)->contractorInvoice(123)->customFields()->list()->all();

// Get a specific custom field
$field = $connector->contractorInvoices(0)->contractorInvoice(123)->customFields()->get(1);

// Update a custom field value
$connector->contractorInvoices(0)->contractorInvoice(123)->customFields()->update(1, [
    'Value' => 'New Value',
]);
```

#### Contractor Invoice Nested Resources Summary

| Resource | List | Get | Create | Update | Delete |
|----------|------|-----|--------|--------|--------|
| Attachment Files | ✓ | ✓ | ✓ | ✓ | ✓ |
| Attachment Folders | ✓ | ✓ | ✓ | ✓ | ✓ |
| Custom Fields | ✓ | ✓ | | ✓ | |

---

## Contractor Jobs

The Contractor Jobs resource provides read-only access to contractor jobs (work assigned to contractors against job cost centers).

### Listing Contractor Jobs

```php
// Basic list (returns ContractorJobListItem objects)
$jobs = $connector->contractorJobs(companyId: 0)->list();

foreach ($jobs->items() as $job) {
    echo "{$job->id}: {$job->projectType}\n";
    echo "  Contractor: {$job->contractor?->name}\n";
    echo "  Total: {$job->total?->incTax}\n";
}

// Detailed list (returns ContractorJobDetail objects in a single request)
$jobs = $connector->contractorJobs(companyId: 0)->listDetailed();

foreach ($jobs->items() as $job) {
    echo "{$job->id}: {$job->description} ({$job->status})\n";
}
```

Both methods support the same fluent search, filtering, and ordering API as the Contractors list:

```php
$jobs = $connector->contractorJobs(companyId: 0)->list()
    ->where('ProjectType', '=', 'Jobs')
    ->orderByDesc('ID')
    ->items();
```

### Getting a Single Contractor Job

```php
$job = $connector->contractorJobs(companyId: 0)->get(contractorJobId: 123);

echo "{$job->description}\n";
echo "  Status: {$job->status}\n";
echo "  Contractor: {$job->contractor?->name}\n";
echo "  Issued: {$job->dateIssued}\n";
echo "  Due: {$job->dueDate}\n";
echo "  Total: {$job->total?->incTax}\n";
```

Optionally specify which columns to return:

```php
$job = $connector->contractorJobs(companyId: 0)->get(contractorJobId: 123, columns: ['ID', 'Description', 'Status', 'Total']);
```

### Contractor Job Response Structures

#### ContractorJobListItem (List Response)

Lightweight object returned by `list()`:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contractor job ID |
| `projectType` | `string` | Project type (e.g. Jobs) |
| `contractor` | `?ContractorJobContractor` | Contractor reference |
| `createdBy` | `?ContractorJobCreatedBy` | Creator reference |
| `total` | `?ContractorJobTotal` | Totals |
| `href` | `string` | API resource URL |

#### ContractorJobDetail (Detailed Response)

Complete contractor job object returned by `get()` and `listDetailed()`:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contractor job ID |
| `projectType` | `string` | Project type |
| `contractor` | `?ContractorJobContractor` | Contractor reference |
| `createdBy` | `?ContractorJobCreatedBy` | Creator reference |
| `status` | `string` | Job status |
| `description` | `string` | Description |
| `dateIssued` | `string` | Date issued |
| `dueDate` | `string` | Due date |
| `contractorSupplyMaterials` | `bool` | Whether the contractor supplies materials |
| `materials` | `float` | Materials cost |
| `currency` | `string` | Currency code |
| `exchangeRate` | `float` | Exchange rate |
| `labor` | `?float` | Labor cost |
| `taxCode` | `?ContractorJobTaxCode` | Tax code |
| `retention` | `?ContractorJobRetention` | Retention settings |
| `total` | `?ContractorJobTotal` | Totals |
| `customFields` | `array` | Custom field values |
| `dateModified` | `?DateTimeImmutable` | Last modification date |
| `href` | `string` | API resource URL |

#### Nested Objects

**ContractorJobContractor:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contractor ID |
| `name` | `string` | Contractor name |
| `contactName` | `string` | Contact name |

**ContractorJobCreatedBy:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Creator ID |
| `name` | `string` | Creator name |
| `type` | `string` | Creator type |
| `typeId` | `int` | Creator type ID |

**ContractorJobTaxCode:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Tax code ID |
| `code` | `string` | Tax code |
| `type` | `string` | Tax type |
| `rate` | `float` | Tax rate |

**ContractorJobRetention:**
| Property | Type | Description |
|----------|------|-------------|
| `amount` | `float` | Retention amount |
| `perClaim` | `float` | Per-claim amount |
| `periodMonths` | `int` | Retention period in months |

**ContractorJobTotal:**
| Property | Type | Description |
|----------|------|-------------|
| `exTax` | `float` | Total excluding tax |
| `incTax` | `float` | Total including tax |
| `reverseChargeTax` | `float` | Reverse charge tax |

---

## Performance Considerations

### Pagination

Contractor lists are paginated automatically. The default page size is 30:

```php
$builder = $connector->contractors(companyId: 0)->list();

// Change page size if needed
$builder->getPaginator()->setPerPageLimit(100);

// Iterate automatically handles pagination
foreach ($builder->items() as $contractor) {
    // Processes all contractors across all pages
}
```

### Avoiding N+1 Queries

When you need full details for multiple contractors, use `listDetailed()`:

```php
// Recommended: full data in a single request
$contractors = $connector->contractors(companyId: 0)->listDetailed()->all();
foreach ($contractors as $contractor) {
    echo "{$contractor->name}: {$contractor->primaryContact?->email}\n";
}

// Avoid: individual get() calls create N+1 queries
$contractors = $connector->contractors(companyId: 0)->list()->all();
foreach ($contractors as $contractor) {
    $full = $connector->contractors(companyId: 0)->get(contractorId: $contractor->id); // N+1 requests - avoid this
}
```

## Error Handling

### Validation Errors

Handle validation errors when creating or updating contractors:

```php
use Simpro\PhpSdk\Simpro\Exceptions\ValidationException;

try {
    $contractorId = $connector->contractors(companyId: 0)->create(data: [
        'GivenName' => 'Peter',
        // Missing FamilyName
    ]);
} catch (ValidationException $e) {
    // Get all validation errors
    $errors = $e->getErrors();

    foreach ($errors as $field => $messages) {
        echo "{$field}: " . implode(', ', $messages) . "\n";
    }
}
```

### Not Found Errors

Handle cases where a contractor doesn't exist:

```php
use Saloon\Exceptions\Request\ClientException;

try {
    $contractor = $connector->contractors(companyId: 0)->get(contractorId: 99999);
} catch (ClientException $e) {
    if ($e->getResponse()->status() === 404) {
        echo "Contractor not found\n";
    } else {
        throw $e;
    }
}
```
