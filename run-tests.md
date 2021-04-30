```bash
#!/bin/bash
export PENGUIN_DB_URL=postgresql+asyncpg://penguin:penguin@localhost/penguin_judge_test
nose2 -v --coverage-report=term --coverage-report=html tests
```