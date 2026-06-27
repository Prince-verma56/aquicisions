1. Setup with file strture and basic server
2. Eslint Prettier setup --> so when you conect it with CI/CD pipelines it automaticly format teh code.

Run --> `npm i eslint @eslint/js prettier eslint-config-prettier eslint-plugin-prettier -D`

to use it by commands after Creating two file -->

npm run lint --> this command check for the code quality issues or the code according to the ESLint rules .

npm run lint:fix --> this command fix the code issues automaticly according to the ESLint rules .

npm run format --> this is command for format teh code according to the  Prettier rules .

3.  npm run db:generate           --> After creating and model ru thsi , it will gievyou a sql file in drizzle folder

4. npm run db:migrate           --> this command will run the sql file and create the table in the database .
