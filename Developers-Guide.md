# ClinicCare EHR System: Developers Guide

This guide defines the engineering standards, workflow, and architectural rules for contributing to the ClinicCare system. 

## 1. Architectural Standards (Modular Monolith)

We follow a strict Modular Monolith architecture. Code is grouped by business domain, not by technical layer.

### Directory Structure Rules
Every domain module (e.g., `patients`, `appointments`, `billing`) must be split into two specific packages:
- `api`: Contains public interfaces and Data Transfer Objects (DTOs). These are the only files other modules can import.
- `internal`: Contains all business logic, entities, controllers, and repositories. Classes here must be package-private.

### Cross-Module Communication
Modules must never query another module's database tables directly. All cross-module communication must flow through the public Facade interfaces.

```java
package com.cliniccare.billing.api;

import java.util.UUID;

public interface BillingFacade {
    InvoiceDto generateInvoice(UUID appointmentId);
}
```

```java
package com.cliniccare.billing.internal;

import com.cliniccare.billing.api.BillingFacade;
import com.cliniccare.billing.api.InvoiceDto;
import java.util.UUID;
import org.springframework.stereotype.Service;

@Service
class BillingServiceImpl implements BillingFacade {

    private final BillingRepository repository;

    public BillingServiceImpl(BillingRepository repository) {
        this.repository = repository;
    }

    @Override
    public InvoiceDto generateInvoice(UUID appointmentId) {
        return new InvoiceDto();
    }
}
```

## 2. Branching Strategy

- **`develop`**: The default integration branch. All active development merges here.
- **`master`**: The stable release branch. Strictly mirrors production.
- **`feature/*`**: Short-lived branches tied to a specific GitHub Issue.
- **`hotfix/*`**: Emergency fixes branching directly from `master`.

## 3. The Daily Developer Workflow

### Step 1: Claim an Issue
Never write code without an assigned GitHub Issue. If a task does not exist, create one using the standard Feature or Bug templates.

### Step 2: Sync and Branch
Always branch off the latest `develop` branch. Your branch name must include the issue number.

```bash
git checkout develop
git pull origin develop
git checkout -b feature/42-extract-billing-module
```

### Step 3: Smart Commits
We use conventional commit prefixes to maintain a clean history. You must include the GitHub Issue number using the `Closes #` syntax to automate the project board.

- `feat:` A new feature.
- `fix:` A bug fix.
- `refactor:` Structural code changes (e.g., LLD extraction).
- `docs:` Documentation updates.

```bash
git add .
git commit -m "feat: implement internal billing facade (Closes #42)"
```

### Step 4: Pull Requests
- Push your feature branch to the remote repository.
- Open a Pull Request targeting the `develop` branch.
- Ensure the PR description links to the original issue.
- At least 1 approval is required before merging.
- Delete the feature branch after a successful merge.