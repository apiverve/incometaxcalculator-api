# Income Tax Calculator API - Ruby Gem

Income Tax Calculator computes US federal income tax and take-home pay from gross income and filing status. It outputs total tax owed, effective and marginal rates, standard deductions, and net monthly income, can add Social Security and Medicare (FICA) for true take-home pay, and with state=NY adds that state's income tax on the same income. Automated estimate; not tax advice.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'apiverve_incometaxcalculator'
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install apiverve_incometaxcalculator
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```ruby
require 'apiverve_incometaxcalculator'

# Initialize the client
client = APIVerve::Incometaxcalculator::Client.new(api_key: "YOUR_API_KEY")

# Make a request
response = client.execute({
  income: 85000,
  rate: 22,
  deduction: 14600
})

# Print the response
puts response
```


### Error Handling

```ruby
begin
  response = client.execute({ income: 85000, rate: 22, deduction: 14600 })
  puts response["data"]
rescue APIVerve::Incometaxcalculator::ValidationError => e
  puts "Validation error: #{e.errors.join(', ')}"
rescue APIVerve::Incometaxcalculator::APIError => e
  puts "API error: #{e.message}"
  puts "Status code: #{e.status_code}"
end
```

### Debug Mode

```ruby
# Enable debug logging
client = APIVerve::Incometaxcalculator::Client.new(
  api_key: "YOUR_API_KEY",
  debug: true
)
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

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/incometaxcalculator?utm_source=rubygems&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/incometaxcalculator?utm_source=ruby&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/incometaxcalculator?utm_source=ruby&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This gem is available under the [MIT License](LICENSE).
