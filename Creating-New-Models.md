The process of creating a new Model is simple, but because Sequelize is not optimized for TypeScript, we need to jump through some hoops.

The command to generate a new model is:

```bash
yarn model:generate --name MODEL_NAME --attributes ATTRIBUTE_1:TYPE_1 ATTRIBUTE_2:TYPE_2 ...
```

For example:

```bash
yarn model:generate --name sample --attributes name:string value:integer extra_data:array:string
```

Table and attribute naming must adhere to our [Database convention]().

For the list of types available, refer the [Sequelize docs](https://sequelize.org/master/manual/model-basics.html#data-types). There is unfortunately no documentation on translating the Sequelize data type to the Sequelize CLI syntax, so you have to experiment a bit with it.

This command will create two files, a migration file, and a model file. You can leave the migration file as is (after checking out that everything is okay), but we need to wrangle with the model file.

1. First, rename the extension of the model file to `.ts`.

2. Then copy everything in `models/sample.ts` and paste it there.

3. Adjust the definitions accordingly, such as the naming, attribute interface, the arguments in `sequelize.define()`, and so on.

4. Remove the comments carried over from `sample.ts` as well.

And you're done! Don't forget to migrate:

```bash
yarn db:migrate
```