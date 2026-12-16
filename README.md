# Product Catalog · TDD & BDD

**IBM Software Engineering · Flask · Behave**

An IBM lab project that connects Flask product endpoints with Python unit tests and Gherkin acceptance scenarios.

[Scenarios](features/products.feature) · [Step definitions](features/steps/web_steps.py) · [API](service/routes.py) · [Tests](tests/test_routes.py)

## Follow a product through the test suite

Start with the product creation scenario. Compare the [fixture loader](features/steps/load_steps.py) with the request sent to `POST /products`, then inspect how the route tests check the response.

## IBM lab setup

In the provided lab environment, review [the setup script](bin/setup.sh), run `bash bin/setup.sh` and open a fresh shell to activate the environment. Check the [Makefile](Makefile) for local dependencies.

| Command | Purpose |
| --- | --- |
| `make db` | Start the database |
| `make tests` | Run unit tests |
| `make lint` | Check code quality |
| `make run` | Start the application |

Use `GET /health` to check the service before running browser scenarios. The exercise is to extend the model tests, routes and feature scenarios together.

## License

Licensed under the Apache License. See [LICENSE](LICENSE)

## Author

John Rofrano, Senior Technical Staff Member, DevOps Champion, @ IBM Research

© IBM Corporation 2023. All rights reserved.
