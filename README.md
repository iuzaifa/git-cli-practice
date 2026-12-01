# Git CLI Practice – Branch Structure

This repository is used to practise Git branching, merging, commits, and branch management.

## Branch Architecture

```text
git-cli-practice/
│
├── main
│   ├── README.md
│   └── package.json
│
├── feature/authentication
│   └── auth/
│       ├── login.js
│       ├── register.js
│       └── logout.js
│
├── feature/products
│   └── products/
│       ├── product-list.js
│       ├── product-details.js
│       └── product-search.js
│
├── feature/cart
│   └── cart/
│       ├── add-to-cart.js
│       ├── remove-from-cart.js
│       └── cart-summary.js
│
└── feature/payment
    └── payment/
        ├── checkout.js
        ├── payment-method.js
        └── payment-status.js
```

## Branch Details

| Branch | Responsibility |
|---|---|
| `main` | Stable application code |
| `feature/authentication` | Login, registration, logout |
| `feature/products` | Product listing, details, search |
| `feature/cart` | Add, remove, cart summary |
| `feature/payment` | Checkout and payment management |

## Git Commands

```bash
# List branches
git branch

# Create a branch
git switch -c feature/authentication

# Switch branch
git switch main

# Merge a feature branch into main
git merge feature/authentication

# View branch history
git log --oneline --graph --all --decorate
```
