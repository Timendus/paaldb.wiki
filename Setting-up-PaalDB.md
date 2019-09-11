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
npm run import

# Start the server
npm start
```

## Development

For development, the easier command to use is `npm run dev` instead of `npm start`.