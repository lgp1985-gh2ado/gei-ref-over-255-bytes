# One Git ref name exceeds 255 UTF-8 bytes

The oversized branch points at the trigger commit and has two components containing repeated U+00E9 characters. Compare with main, which has an ordinary ref name. Count UTF-8 bytes, not characters.

This repository contains synthetic data only. It is a source fixture, not a record of a migration result.

[Documented migration limits](https://docs.github.com/en/migrations/using-github-enterprise-importer/ado/understand-migrations-from-azure-devops-to-github#limitations-on-migrated-data)
