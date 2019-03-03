Coverband should work with Resque out of box as long as the resque library is loaded before coverband. Just ensure resque comes before coverband within your Gemfile.

```ruby
source 'https://rubygems.org'

gem 'resque'
gem 'coverband'
gem 'rake'
```

The integration logic can be found [here](https://github.com/danmayer/coverband/blob/master/lib/coverband/integrations/resque.rb).