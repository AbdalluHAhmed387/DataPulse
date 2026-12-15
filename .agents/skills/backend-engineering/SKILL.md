# Backend engineering

Use for server logic, APIs, and data processing.

1. Identify entry points, runtime, dependencies, and configuration.
2. Separate validation, business logic, I/O, and presentation where useful.
3. Validate inputs and handle failures without exposing secrets or stack traces.
4. Keep external calls bounded, timeout-aware, and mockable.
5. Add focused tests and update environment docs.

Do not invent service layers or databases without need. Keep secrets outside source.