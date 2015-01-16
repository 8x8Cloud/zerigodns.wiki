# Official Zerigo DNS Gem

> Just a draft, more to add.  None of the links work yet since the gem isn't published.

Welcome to the wiki of the Official Zerigo DNS Gem.


## Getting Started

### Configuring the gem

In your gemfile, put:

```
gem 'zerigodns', version: '~> 1.0.0'
```

Before you use the REST API, you will need to initialize it with your API key and e-mail address:

```ruby
require 'zerigodns'

ZerigoDNS.configure do |config|
  config.user = 'you@email.com'
  config.api_key = 'yourtokengoeshere'
end
```

## Basic Operations

### Creating a zone

```ruby
domain = ZerigoDNS::Zone.create(domain: 'yourdomain.com', ns_type: 'pri_sec')
```

### Deleting a zone

```ruby
domain.destroy
```

> _Dragos: I believe we should also say that deleting can be done through `ZerigoDNS::Zone.destroy(domain_id)`_

### Creating a host record

Assuming `domain` is a zone

```ruby
host = ZerigoDNS::Host.create(zone_id: domain.id, hostname: 'www', host_type: 'A', ttl: 86400, data: '10.10.10.10')
```

### Updating a host record

#### Using `update_or_create`

Assuming `host` is a host record.

```ruby
#                                      hostname type ttl     data
described_class.update_or_create(domain, 'www', 'A', 86400, '10.10.10.10')
```

The host record updated will be the first host record found by its fully qualified domain name

### Finding a host record

##### Using `Host.find_all_by_hostname`

Assuming `domain` is a zone

```ruby
@hosts = Host.find_all_by_hostname(domain, 'www')
```

You can then search through `@hosts` to find the desired host record.

### Deleting a host record

```ruby
host.destroy
```

> _Dragos: Same as the domain, I believe we should also say that deleting can be done through `ZerigoDNS::Host.destroy(domain_id)`_

## Contributing

It's easy, just fork the repository, create a feature branch, then when you are ready, create a pull request.  If you are proposing a new feature, feel free to create an issue first so we can give you feedback.

## Full Reference

You can find the full documentation on [RubyDoc.info](http://www.rubydoc.info/gems/zerigodns).