name: PR Lint

on:
  pull_request:
    branches:
      - main

jobs:
  lint:
    runs-on: [self-hosted]

    steps:
      - name: Checkout repository
        uses: actions/checkout@v6

      - name: Setup Node
        uses: actions/setup-node@v5
        with:
          node-version: 22

      - name: Install dependencies
        run: yarn install --frozen-lockfile

      - name: Run lint
        run: yarn lint
