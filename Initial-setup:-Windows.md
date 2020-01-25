# Schedules

If you haven't already, please follow the [SRCT initial setup instructions for Windows](https://github.com/srct/welcome/blob/master/initial-setup-windows.md) to install the prerequisite software.

Open Git Bash and navigate to your SRCT projects directory.

### 1. Install Ruby

Unfortunately, Chocolatey doesn't work well with Ruby. Download from this link instead, and follow the setup instructions:

https://github.com/oneclick/rubyinstaller2/releases/download/RubyInstaller-2.6.5-1/rubyinstaller-devkit-2.6.5-1-x64.exe

After the setup, the DevKit installer will appear. Enter `1` and press enter to install the DevKit.

### 2. Install Bundler

Bundler is the ruby program used to install ruby packages. To install it, simply run

    gem install bundler

### 3. Clone Schedules

In your SRCT projects directory, run the following command to clone the Schedules codebase to your machine

    git clone git@github.com:srct/schedules.git

Run `cd schedules/schedules` to enter into the project directory.

### 4. Install dependencies

To install the Ruby dependencies, run

    bundle install

This will probably fail -- if it does, run `rm Gemfile.lock` and try again.

Next, to install the JavaScript dependencies, run

    yarn install

If this fails, run `rm yarn.lock` and try again.

### 5. Setup database

Open cmd.exe as an administrator and run `mysql -uroot -p` and then type `root` and enter to login to MySQL. Run the following commands to create the development and test databases for Schedules:

    CREATE DATABASE schedules_dev;
    CREATE DATABASE schedules_test;

Next, go back to Git Bash and run the following commands to load the database with the last semester's data:

    rails db:migrate
    rails runner db/seeds.rb update

### 6. Run Schedules!

Finally, run this to start the Schedules development server:

    rails s

Navigate in your web browser to localhost:3000 to see Schedules in action!
