### Rails starting

1. Starts a new project:

        rails project -d postgresql
1. Configure your database connection settings, edit:

        project/config/database.yml
1. Create your database:

        rake db:create
1. Generate controller:

        rails generate controller home index
1. Scaffold:

        rails generate scaffold Post name:string title:string content:text
1. The types supported by Active Record are
    
        :primary_key, :string, :text, :integer, :float, :decimal, :datetime, 
        :timestamp, :time, :date, :binary, :boolean</pre>
1. Run a specific unit test from your project folder:

        rake test:units TEST=test/unit/your_model_test.rb
1. Check for pending migrations:

        rake db:abort_if_pending_migrations
1. Generate a migration stub file:

        rails generate migration AddCityToPerson
1. Load all fixtures:

        rake db:fixtures:load
1. Load a specific fixture

        rake db:fixtures:load FIXTURES=your_fix.yml
1. View all routes

        rake routes