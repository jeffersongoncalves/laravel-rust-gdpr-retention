![Laravel Rust GDPR Retention](banners/laravel-rust-gdpr-retention.png)

# Laravel Rust GDPR Retention

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-rust-gdpr-retention?style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-gdpr-retention/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-rust-gdpr-retention/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-gdpr-retention/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-rust-gdpr-retention?style=flat-square)](LICENSE.md)

GDPR retention (Art. 5(1)(e), storage limitation) for [Laravel for Rust](https://laravel.com/rust). Personal data may be kept no longer than its purpose needs: this crate reads the retention period declared on each [laravel-rust-gdpr](https://github.com/jeffersongoncalves/laravel-rust-gdpr) field and, once it ends, anonymizes that column with the column's own strategy.

- **Per column:** `name` can expire after 1 year while `email` lasts 2.
- **`Keep` columns are nullified when their retention ends.** `Keep` only protects a column from erasure the subject asks for while a legal duty to store it lasts; that duty ends with the retention period.
- **Tombstones:** which column of which record was anonymized, without any personal data. Nothing is anonymized twice, and after a backup restore `gdpr:retention-reapply` erases the data that came back.

The work runs on the [laravel-rust-privacy](https://github.com/jeffersongoncalves/laravel-rust-privacy) engine.

Rust port of [jeffersongoncalves/laravel-gdpr-retention](https://github.com/jeffersongoncalves/laravel-gdpr-retention).

> Laravel for Rust is in beta (0.x). This crate follows it and may break with it until 1.0.
>
> This crate gives you tooling. It does not make you compliant on its own. Retention periods need legal review.

## Installation

```toml
[dependencies]
laravel-rust-gdpr = { git = "https://github.com/jeffersongoncalves/laravel-rust-gdpr" }
laravel-rust-gdpr-retention = { git = "https://github.com/jeffersongoncalves/laravel-rust-gdpr-retention" }
```

```rust
use laravel::time::ToSpan;
use laravel_rust_gdpr::{Field, GdprServiceProvider, ModelSpec, Strategy};
use laravel_rust_gdpr_retention::GdprRetentionServiceProvider;

Application::configure()
    .with_providers(|providers| {
        providers.add(GdprServiceProvider::new().model(
            ModelSpec::new("Customer", "customers")
                .field(Field::new("name").anonymize(Strategy::Mask).retention(1.year()))
                .field(Field::new("email").anonymize(Strategy::Hash).retention(2.years()))
                .field(Field::new("tax_id").anonymize(Strategy::Keep).retention(5.years())), // nullified after 5 years
        ));
        providers.add(GdprRetentionServiceProvider); // daily run + commands
    })
```

The period counts from the model's retention start column (`created_at` by default, change it with `ModelSpec::retention_start(column)`). Tombstones live in the engine's tables, added by its migrations.

## Usage

The provider schedules the retention daily. By hand:

```bash
your-app gdpr:retention --dry-run      # count what would be anonymized
your-app gdpr:retention
your-app gdpr:retention-reapply        # after restoring a backup
```

From code:

```rust
use laravel_rust_gdpr_retention::{reapply, run};

for row in run(false).await? {
    println!("{}.{} ({}): {}", row.model, row.column, row.retention, row.records);
}
reapply().await?; // columns re-anonymized
```

Both return `laravel::Result`: a failed query or a missing hash key (`GDPR_HASH_KEY` / `APP_KEY`) is an error, not a silent zero.

## Testing

```bash
cargo test
```

On Windows, run the database tests in Docker (`rust:1`); SQLite paths on `D:\` trip the test database.

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
