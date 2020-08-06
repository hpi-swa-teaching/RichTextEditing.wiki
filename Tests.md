# Tests
This page is designed to give you an overview on how we designed our tests.

## Basic structure
Our tests live in the `RichTextEditing-Tests` package, utility classes like superclasses for our tests live in the `RichTextEditing-Tests-Utilities` package.

Each component to test (mostly) has its own class in the `RichTextEditing-Tests` package. The classes always end with the `Tests` suffix. Amongst others a test class should contain the following categories:
- `acceptance-tests` - This category contains all and only acceptance tests.
- `unit-tests` - This category contains all and only unit tests.
- `constants` - This category contains all constants like label button names or test texts.
- `utilities` - This category contains utility methods used in tests (NOT constants etc.).
- `resources` - Used for methods like `setUp` or `tearDown`.

## Acceptance tests
As you might have already noticed, we and our predecessors used **Acceptance Testing** as a XP practice. The reason is mostly because up to now project made have use of Morphs and providing a user interface. The acceptance tests follow the strict naming scheme `testUS{IssueNumber}{Testname}`, e.g. `testUS04saveButtonExists`. They should be very well understandable by the customer, thus we try to capsulate procedures using descriptive names.

## Unit tests
Nevertheless we ultimately decided to write unit tests as well. We found that we could not test our code sufficiently by just using acceptance tests. Unit tests must not be understandable by the customer but of course by the developers. The naming scheme is `test{Testname}`. Using unit tests as well as acceptance tests we reached a coverage of about 97%.