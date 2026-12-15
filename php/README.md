# Income Tax Calculator API - PHP Package

Income Tax Calculator computes US federal income tax and take-home pay from gross income and filing status. It outputs total tax owed, effective and marginal rates, standard deductions, and net monthly income, can add Social Security and Medicare (FICA) for true take-home pay, and with state=NY adds that state's income tax on the same income. Automated estimate; not tax advice.

## Installation

Install via Composer:

```bash
composer require apiverve/incometaxcalculator
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```php
<?php

require_once 'vendor/autoload.php';

use APIVerve\Incometaxcalculator\Client;

// Initialize the client
$client = new Client('YOUR_API_KEY');

// Make a request
$response = $client->execute([
    'income' => 85000,
    'rate' => 22,
    'deduction' => 14600
]);

// Print the response
print_r($response);
```


### Error Handling

```php
use APIVerve\Incometaxcalculator\Client;
use APIVerve\Incometaxcalculator\Exceptions\APIException;
use APIVerve\Incometaxcalculator\Exceptions\ValidationException;

try {
    $response = $client->execute(['income' => 85000, 'rate' => 22, 'deduction' => 14600]);
    print_r($response['data']);
} catch (ValidationException $e) {
    echo "Validation error: " . implode(', ', $e->getErrors());
} catch (APIException $e) {
    echo "API error: " . $e->getMessage();
    echo "Status code: " . $e->getStatusCode();
}
```

### Debug Mode

```php
// Enable debug logging
$client = new Client(
    apiKey: 'YOUR_API_KEY',
    debug: true
);
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "income": 85000,
    "rate": 22,
    "deduction": 0,
    "taxableIncome": 85000,
    "totalTax": 18700,
    "incomeAfterTax": 66300,
    "monthlyTax": 1558.33,
    "monthlyIncome": 5525
  }
}
```

## Requirements

- PHP 7.4 or higher
- Guzzle HTTP client

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/incometaxcalculator?utm_source=packagist&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/incometaxcalculator?utm_source=php&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/incometaxcalculator?utm_source=php&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This package is available under the [MIT License](LICENSE).
