The process of creating a new Model is simple, but because Sequelize is not optimized for TypeScript, we need to jump through some hoops.

The command to generate a new model is:

```bash
yarn model:generate --name MODEL_NAME --attributes ATTRIBUTE_1:TYPE_1, ATTRIBUTE_2:TYPE_2, ...
```

For example:

```bash
yarn model:generate --name sample --attributes name:string value:integer, extra_data:array:string
```

Table and attribute naming must adhere to our [Database conventions](https://github.com/indocom/pinus-server/wiki/Database-Conventions).

For the list of types available, refer the [Sequelize docs](https://sequelize.org/master/manual/model-basics.html#data-types). There is unfortunately no documentation on translating the Sequelize data type to the Sequelize CLI syntax, so you have to experiment a bit with it.

This command will create two files, a migration file, and a model file. You can leave the migration file as is (after checking out that everything is okay), but we need to wrangle with the model file.

1. Rename the extension of the model file to `.ts`.

2. Copy everything in `models/sample.ts` and paste it there.

3. Adjust the definitions according to your new model, such as the naming, attribute interface, the arguments in `sequelize.define()`, and so on.

4. Remove the comments carried over from `sample.ts` as well.

5. Go to `models/index.ts`, import the model factory function, and call it as a new property to the `db` object. Refer to the `Sample` property there.

We're done! Don't forget to migrate:

```bash
yarn db:migrate
```

To further check that your models are properly defined, you should [Implement data operation functions](https://github.com/indocom/pinus-server/wiki/Implementing-Data-Operations) and test by calling it.

Moreover, it would be nice if the database is not so blank, so we can emulate the normal conditions. You can [Make a seed file](https://github.com/indocom/pinus-server/wiki/Making-a-Seed-File) to achieve that.

