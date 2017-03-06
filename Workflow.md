# Workflow

## Data models

1. Create entry in Data Models wiki page for the model
2. Note down database fields, model methods and relationships
3. Create factory in database/factories/ModelFactory.php
4. Create unit tests in tests/Models/<modelname>Test.php
5. Create model with `php artisan make:model App\Models\<ModelName>`
6. Implement model logic (relationship methods etc)
