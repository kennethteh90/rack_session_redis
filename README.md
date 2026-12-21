# Rack Session Redis

Rack session middleware backed by Redis. This is a modified `Rack::Session::Redis` store, updated for Redis 4.6 and 5.0 (`SET` with `ex:` instead of the old `setex` helper).

Maintained lightly for historical links. Current portfolio: [kennethteh90.github.io](https://kennethteh90.github.io).

## Installation

```ruby
gem 'rack_session_redis'
```

```bash
bundle install
```

## Usage

```ruby
use Rack::Session::Redis,
    redis_server: 'redis://127.0.0.1:6379/0/rack:session'
```

The Redis URL path selects the database and key prefix: `/0/rack:session` uses database 0 and prefixes keys with `rack:session`. Sessions expire after one day by default.

The middleware stores both the private and public session ids, matching Rack's session id interface, and falls back to the public id when reading an older session.

## Development

```bash
bin/setup
bundle exec rake spec
```

## License

[MIT](LICENSE.txt)
