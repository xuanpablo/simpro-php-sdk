# Sites Resource

The Sites resource provides full CRUD operations for managing sites (locations) in your Simpro environment, plus bulk operations and nested resources for contacts and custom fields.

## Listing Sites

### Basic List

Returns all sites with pagination support. The list returns `SiteListItem` objects with minimal fields:

```php
$sites = $connector->sites(companyId: 0)->list();

foreach ($sites->items() as $site) {
    echo "{$site->id}: {$site->name}\n";
}
```

**Note:** For full site details (address, primary contact, customers, rates, etc.), use `listDetailed()` below or `get()` to retrieve individual sites by ID.

### List Sites with Full Details

Returns all sites with all available columns in a single request, avoiding N+1 queries:

```php
$sites = $connector->sites(companyId: 0)->listDetailed();

foreach ($sites->items() as $site) {
    echo "{$site->id}: {$site->name}\n";

    if ($site->address) {
        echo "  City: {$site->address->city}\n";
    }

    if ($site->primaryContact) {
        echo "  Contact: {$site->primaryContact->givenName} {$site->primaryContact->familyName}\n";
    }

    foreach ($site->customers ?? [] as $customer) {
        echo "  Customer: {$customer->companyName}\n";
    }

    foreach ($site->customFields ?? [] as $field) {
        echo "  {$field->name}: {$field->value}\n";
    }
}
```

**Note:** This method requests all available columns from the API (ID, Name, Address, BillingAddress, BillingContact, PrimaryContact, PublicNotes, PrivateNotes, Zone, PreferredTechs, PreferredTechnicians, DateModified, Customers, CustomFields, Rates), returning `SiteListDetailedItem` objects. Use this when you need full details for multiple sites to avoid making individual `get()` calls.

### Filtering Sites

Use the fluent search API or array-based filters:

#### Fluent Search API (Recommended)

```php
use Simpro\PhpSdk\Simpro\Query\Search;

// Search by name
$sites = $connector->sites(companyId: 0)->list()
    ->search(Search::make()->column('Name')->find('Head Office'))
    ->items();

// Multiple criteria
$sites = $connector->sites(companyId: 0)->list()
    ->search([
        Search::make()->column('Name')->startsWith('Exampleton'),
    ])
    ->matchAll()
    ->orderBy('Name')
    ->items();
```

#### Array-Based Syntax

```php
// Search by name
$sites = $connector->sites(companyId: 0)->list(['Name' => '%25Head%25']);

// Order by name
$sites = $connector->sites(companyId: 0)->list(['orderby' => 'Name']);
```

### Ordering Results

```php
// Order by name ascending
$sites = $connector->sites(companyId: 0)->list()
    ->orderBy('Name')
    ->items();

// Order by name descending
$sites = $connector->sites(companyId: 0)->list()
    ->orderByDesc('Name')
    ->items();

// Order by ID
$sites = $connector->sites(companyId: 0)->list()
    ->orderBy('ID')
    ->items();
```

## Getting a Single Site

### Get by ID

Returns complete information for a specific site:

```php
$site = $connector->sites(companyId: 0)->get(siteId: 123);

return [
    'id' => $site->id,
    'name' => $site->name,
    'address' => $site->address,
    'billingAddress' => $site->billingAddress,
    'primaryContact' => $site->primaryContact,
    'publicNotes' => $site->publicNotes,
    'zone' => $site->zone,
    'customers' => $site->customers,
];
```

### Get with Specific Columns

Optionally specify which columns to return:

```php
$site = $connector->sites(companyId: 0)->get(siteId: 123, columns: ['ID', 'Name', 'Address', 'PrimaryContact']);
```

## Creating a Site

Create a new site:

```php
$siteId = $connector->sites(companyId: 0)->create(data: [
    'Name' => 'Head Office',
    'Address' => [
        'Address' => '123 Business Street',
        'City' => 'Brisbane',
        'State' => 'QLD',
        'PostalCode' => '4000',
        'Country' => 'Australia',
    ],
]);

echo "Created site with ID: {$siteId}\n";
```

## Updating a Site

Update an existing site:

```php
$response = $connector->sites(companyId: 0)->update(siteId: 123, data: [
    'Name' => 'Head Office (Relocated)',
    'PublicNotes' => 'New premises as of 2024',
]);

if ($response->successful()) {
    echo "Site updated successfully\n";
}
```

## Deleting a Site

Delete a site:

```php
$response = $connector->sites(companyId: 0)->delete(siteId: 123);

if ($response->successful()) {
    echo "Site deleted successfully\n";
}
```

## Bulk Operations

Create, update, or delete multiple sites in a single request:

```php
// Bulk create
$response = $connector->sites(companyId: 0)->bulkCreate([
    ['Name' => 'North Depot'],
    ['Name' => 'South Depot'],
]);

$ids = $response->resourceIds();

// Bulk update (each item must include an 'ID' key)
$response = $connector->sites(companyId: 0)->bulkUpdate([
    ['ID' => 101, 'Name' => 'North Depot (Updated)'],
    ['ID' => 102, 'Name' => 'South Depot (Updated)'],
]);

if ($response->allSuccessful()) {
    echo "All sites updated\n";
}

// Bulk delete
$messages = $connector->sites(companyId: 0)->bulkDelete([101, 102]);
```

`bulkCreate()` and `bulkUpdate()` return a `BulkResponse`; `bulkDelete()` returns an array of result messages. See [BulkResponse](#bulkresponse) below.

## Response Structures

### SiteListItem (List Response)

Lightweight object returned by `list()`. Contains only minimal fields:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Site ID |
| `name` | `string` | Site name |

**Note:** For full site details, use `listDetailed()` for bulk retrieval or `get()` for individual sites.

### SiteListDetailedItem (Detailed Response)

Complete site object returned by `get()` and `listDetailed()`:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Site ID |
| `name` | `?string` | Site name |
| `address` | `?Address` | Physical address |
| `billingAddress` | `?Address` | Billing address |
| `billingContact` | `?string` | Billing contact name |
| `primaryContact` | `?SitePrimaryContact` | Primary contact details |
| `publicNotes` | `?string` | Public notes |
| `privateNotes` | `?string` | Private notes |
| `zone` | `?Reference` | Zone |
| `preferredTechs` | `?array` | Preferred technicians |
| `preferredTechnicians` | `?array` | Preferred technicians |
| `dateModified` | `?DateTimeImmutable` | Last modification date |
| `customers` | `?array<SiteCustomerReference>` | Associated customers |
| `customFields` | `?array<CustomField>` | Custom field values |
| `rates` | `?SiteRates` | Site rates |

### Nested Objects

**Address:**
| Property | Type | Description |
|----------|------|-------------|
| `address` | `?string` | Street address |
| `city` | `?string` | City |
| `state` | `?string` | State/province |
| `postalCode` | `?string` | Postal/ZIP code |
| `country` | `?string` | Country |

**SitePrimaryContact:**
| Property | Type | Description |
|----------|------|-------------|
| `contact` | `?SiteContactReference` | Linked site contact |
| `title` | `?string` | Title (Mr, Ms, etc.) |
| `givenName` | `?string` | First name |
| `familyName` | `?string` | Last name |
| `email` | `?string` | Email address |
| `workPhone` | `?string` | Work phone |
| `cellPhone` | `?string` | Mobile phone |
| `fax` | `?string` | Fax number |
| `position` | `?string` | Job position |
| `preferredNotificationMethod` | `?string` | Preferred notification method |

**SiteContactReference:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contact ID |
| `givenName` | `?string` | First name |
| `familyName` | `?string` | Last name |
| `email` | `?string` | Email address |

**SiteCustomerReference:**
| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Customer ID |
| `companyName` | `?string` | Company name |
| `givenName` | `?string` | Given name (for individuals) |
| `familyName` | `?string` | Family name (for individuals) |

**SiteRates:**
| Property | Type | Description |
|----------|------|-------------|
| `serviceFee` | `?float` | Service fee |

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

### List All Sites Ordered by Name

```php
$sites = $connector->sites(companyId: 0)->list()
    ->orderBy('Name')
    ->all();

foreach ($sites as $site) {
    echo "{$site->id}: {$site->name}\n";
}
```

### Build Site Dropdown

```php
$sites = $connector->sites(companyId: 0)->list()
    ->orderBy('Name')
    ->all();

$options = [];
foreach ($sites as $site) {
    $options[] = [
        'value' => $site->id,
        'label' => $site->name,
    ];
}

return $options;
```

### Export Sites with Customers

```php
$sites = $connector->sites(companyId: 0)->listDetailed()->all();

$export = [];
foreach ($sites as $site) {
    $export[] = [
        'ID' => $site->id,
        'Name' => $site->name,
        'City' => $site->address?->city,
        'Zone' => $site->zone?->name,
        'Customers' => implode(', ', array_map(
            fn ($customer) => $customer->companyName ?? "{$customer->givenName} {$customer->familyName}",
            $site->customers ?? [],
        )),
    ];
}

return $export;
```

## Nested Resources

Sites have nested resources accessible via the `site()` scope method:

```php
$scope = $connector->sites(companyId: 0)->site(siteId: 123);
```

### Contacts

Manage contacts for a specific site, including bulk operations:

```php
// List contacts (returns SiteContactListItem objects)
$contacts = $connector->sites(0)->site(123)->contacts()->list();

foreach ($contacts->items() as $contact) {
    echo "{$contact->id}: {$contact->givenName} {$contact->familyName}\n";
}

// List contacts with full details (returns SiteContact objects)
$contacts = $connector->sites(0)->site(123)->contacts()->listDetailed();

foreach ($contacts->items() as $contact) {
    echo "{$contact->title} {$contact->givenName} {$contact->familyName}\n";
    echo "  Email: {$contact->email}\n";
    echo "  Position: {$contact->position}\n";
}

// Get a specific contact
$contact = $connector->sites(0)->site(123)->contacts()->get(456);

// Get a contact with specific columns
$contact = $connector->sites(0)->site(123)->contacts()->get(456, columns: ['ID', 'GivenName', 'FamilyName', 'Email']);

// Create a contact
$contactId = $connector->sites(0)->site(123)->contacts()->create([
    'Title' => 'Ms',
    'GivenName' => 'Jane',
    'FamilyName' => 'Doe',
    'Email' => 'jane.doe@example.com',
    'WorkPhone' => '555-0100',
    'Position' => 'Manager',
]);

// Update a contact
$connector->sites(0)->site(123)->contacts()->update(456, [
    'Position' => 'Senior Manager',
    'WorkPhone' => '555-0199',
]);

// Delete a contact
$connector->sites(0)->site(123)->contacts()->delete(456);

// Bulk create contacts
$response = $connector->sites(0)->site(123)->contacts()->bulkCreate([
    ['GivenName' => 'Jane', 'FamilyName' => 'Doe'],
    ['GivenName' => 'John', 'FamilyName' => 'Smith'],
]);

// Bulk update contacts (each item must include an 'ID' key)
$response = $connector->sites(0)->site(123)->contacts()->bulkUpdate([
    ['ID' => 456, 'Position' => 'Senior Manager'],
    ['ID' => 457, 'Position' => 'Site Supervisor'],
]);

// Bulk delete contacts
$messages = $connector->sites(0)->site(123)->contacts()->bulkDelete([456, 457]);
```

#### SiteContact Response Structure

The `SiteContact` DTO returned by `get()` and `listDetailed()` includes:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Contact ID |
| `title` | `?string` | Title (Mr, Ms, etc.) |
| `givenName` | `?string` | First name |
| `familyName` | `?string` | Last name |
| `email` | `?string` | Email address |
| `workPhone` | `?string` | Work phone |
| `fax` | `?string` | Fax number |
| `cellPhone` | `?string` | Mobile phone |
| `altPhone` | `?string` | Alternative phone |
| `department` | `?string` | Department |
| `position` | `?string` | Job position |
| `notes` | `?string` | Notes |
| `customFields` | `?array<CustomField>` | Custom field values |
| `dateModified` | `?DateTimeImmutable` | Last modification date |
| `primaryContact` | `?bool` | Whether this is the site's primary contact |

### Custom Fields

Manage custom field values for a site. Supports read and update operations only:

```php
// List all custom fields
$fields = $connector->sites(0)->site(123)->customFields()->list()->all();

// Get a specific custom field
$field = $connector->sites(0)->site(123)->customFields()->get(1);

// Update a custom field value
$connector->sites(0)->site(123)->customFields()->update(1, [
    'Value' => 'New Value',
]);
```

The `SiteCustomFieldValue` DTO includes:

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Custom field ID |
| `name` | `?string` | Field name |
| `type` | `?string` | Field type |
| `isMandatory` | `?bool` | Whether the field is mandatory |
| `listItems` | `?array<string>` | Available options for list fields |
| `value` | `mixed` | Current value |

### Nested Resources Summary

| Resource | List | List Detailed | Get | Create | Update | Delete | Bulk |
|----------|------|---------------|-----|--------|--------|--------|------|
| Contacts | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Custom Fields | ✓ | | ✓ | | ✓ | | |

## Performance Considerations

### Pagination

Site lists are paginated automatically. The default page size is 30:

```php
$builder = $connector->sites(companyId: 0)->list();

// Change page size if needed
$builder->getPaginator()->setPerPageLimit(100);

// Iterate automatically handles pagination
foreach ($builder->items() as $site) {
    // Processes all sites across all pages
}
```

### Avoiding N+1 Queries

When you need full details for multiple sites, use `listDetailed()`:

```php
// Recommended: full data in a single request
$sites = $connector->sites(companyId: 0)->listDetailed()->all();
foreach ($sites as $site) {
    echo "{$site->name}: {$site->address?->city}\n";
}

// Avoid: individual get() calls create N+1 queries
$sites = $connector->sites(companyId: 0)->list()->all();
foreach ($sites as $site) {
    $full = $connector->sites(companyId: 0)->get(siteId: $site->id); // N+1 requests - avoid this
}
```

## Error Handling

### Validation Errors

Handle validation errors when creating or updating sites:

```php
use Simpro\PhpSdk\Simpro\Exceptions\ValidationException;

try {
    $siteId = $connector->sites(companyId: 0)->create(data: [
        'Name' => '', // Empty name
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

Handle cases where a site doesn't exist:

```php
use Saloon\Exceptions\Request\ClientException;

try {
    $site = $connector->sites(companyId: 0)->get(siteId: 99999);
} catch (ClientException $e) {
    if ($e->getResponse()->status() === 404) {
        echo "Site not found\n";
    } else {
        throw $e;
    }
}
```
