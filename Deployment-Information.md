# Get up and running 

* Install Elixir (brew install elixir) 

* Install hex (mix install local.hex) 

* Pull down project 

* In folder do `sh setup.sh` for setup and `sh start.sh` for startup.  OR 

       * Install dependencies with mix deps.get
       
       * Create and migrate your database with mix ecto.create && mix ecto.migrate 
       
       * Install Node.js dependencies with npm install
       
       * Start Phoenix endpoint with mix phoenix.server

Visit at `localhost:4000`