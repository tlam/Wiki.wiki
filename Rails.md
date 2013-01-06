### Rails 3

If you have been playing with Rails 3 since beta 1, you might want to check your @~/rails_project/Gemfile@ to make sure it's using the proper beta version.  For instance, if you currently have Rails beta 3 installed but developed a Rails 3 project from the first beta, you might change the following line in your @Gemfile@ from:
`gem "rails", "3.0.0.beta"` to `gem "rails", "3.0.0.beta3"`

Alternatively, just start a new project with your current version of Rails and check the content of the newly generated @Gemfile@,

1. Starts a new project:

        rails project -d postgresql
1. Configure your database connection settings, edit:

        project/config/database.yml
# Create your database:
<pre>rake db:create</pre>
# Generate controller:
<pre>rails generate controller home index</pre>
# Scaffold:
<pre>rails generate scaffold Post name:string title:string content:text</pre>
# The types supported by Active Record are
<pre>:primary_key, :string, :text, :integer, :float, :decimal, :datetime, 
:timestamp, :time, :date, :binary, :boolean</pre>
# Run a specific unit test from your project folder:
<pre>rake test:units TEST=test/unit/your_model_test.rb</pre>
# Check for pending migrations:
<pre>rake db:abort_if_pending_migrations</pre>
# Generate a migration stub file:
<pre>rails generate migration AddCityToPerson</pre>
# Load all fixtures:
<pre>rake db:fixtures:load</pre>
# Load a specific fixture
<pre>rake db:fixtures:load FIXTURES=your_fix.yml</pre>
# View all routes
<pre>rake routes</pre>