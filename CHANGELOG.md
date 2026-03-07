<!-- SPDX-FileCopyrightText: 2025 Milos Vasic -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-03-06

### Added
- Initial release extracted from Yole monolith
- `NetworkStorageDatabase` - Interface for storage metadata persistence with CRUD, sync, cache, and operation tracking
- `NetworkStorage` - Entity type for storage connections with computed properties (available space, usage percentage)
- `NetworkDocument` - Entity type for remote documents with file type detection and formatted sizes
- `CacheEntry` - Entity type for local cache management
- `NetworkOperation` - Entity type for tracking upload/download operations
- Enums: `StorageType`, `SyncStatus`, `DocumentPermission`, `OperationType`, `OperationStatus`, `DocumentType`, `ConflictResolution`
- Immutable entity modification via `withOnlineStatus()`, `withSyncStatus()`
- Kotlin Multiplatform support (Android, Desktop/JVM, iOS, Wasm/JS)
- Comprehensive test suite
- CI/CD via GitHub Actions

### Infrastructure
- Gradle build with version catalog
- Kover code coverage
- SPDX license headers (Apache-2.0)
