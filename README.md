# 📦 Sorted Linked List

> A lightweight PHP app that maintains a sorted linked list of integers or strings with 
> optional uniqueness and configurable sort order.


## 🚀 Features

- ✅ Maintains sorted order at insertion
- ✅ Supports `int` or `string` (but not both)
- ✅ Optional uniqueness enforcement
- ✅ Iterable, Countable, JSON serializable
- ✅ No external dependencies
- ✅ PHPStan => `docker exec -it laravel_app ./vendor/bin/phpstan analyze (--level) app`
- ✅ PHPCS => `docker exec -it laravel_app ./vendor/bin/phpcs`
- ✅ Unit Tests => `docker exec -it laravel_app ./vendor/bin/phpunit --testdox`
- ✅ PSR-12 compliant

---

## 🛠️ Requirements

- Docker + Docker Compose

---

## 📦 Installation

```bash
docker compose up --build
```

---

## 📦 Planned Improvements (v2)

The current version of `SortedLinkedList` is a standalone class designed for internal use in PHP projects (e.g., Laravel).

**Planned for version 2.0:**

- 🎯 Extract into a standalone Composer package
- 📦 Installable via: `composer require yourname/sorted-linked-list`
- 📚 Document public API using PHPDoc and Swagger

This will make the library reusable in any PHP project as a clean, dependency-free sorted data structure.

