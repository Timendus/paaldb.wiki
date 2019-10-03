## Getting it up and running

```bash
# Get the repo
git clone git@github.com:Timendus/paaldb.git
cd paaldb

# Configure your database credentials
cp config/config_example.json config/config.json
vim config/config.json

# Install dependencies
npm install

# Initialize the database
npx sequelize db:create
npx sequelize db:migrate

# Do an initial import
node scripts/import.js

# Start the server in development mode
npm run dev
```