# Rails 3 under development environment

1. Install rvm
1. From your rails project, install your gems to `vendor/bundle`

        bundle install --path vendor/bundle
1. In your rails project, there will be a file called `.bundle/config` created which will have:

        ---
        BUNDLE_PATH: vendor/bundle
        BUNDLE_DISABLE_SHARED_GEMS: '1'
1. Start rails from `script/rails` which will use gems from `vendor/bundle`:

        script/rails s

_NOTE:_ The above is similar to Python's virtualenv in isolating specific library versions to a specific location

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
1. Run a script under the Rails environment where `test.rb` is at the project root folder:

        script/rails runner "eval(File.read 'test.rb')"
1. Rake under a specific environment:

        rake db:schema:load RAILS_ENV=staging
1. Running the console under a custom `staging` environment:

        script/rails c staging
