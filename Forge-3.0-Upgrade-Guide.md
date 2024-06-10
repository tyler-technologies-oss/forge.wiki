This page outlines the new features and breaking changes associated with upgrading to Forge 3.0. While the [upgrade utility](#upgrade-utility) 
will handle most of the heavy lifting for you, there are some manual changes that may need to be made to your application.

## Features

Many new features have been added to Forge 3.0. Below is a comprehensive list of each feature and how to use it on a per-component basis.

## Libraries

**Important** Make sure that you upgrade any libraries that your application(s) depends on **beforehand**. This is very important because you will
not be able to properly upgrade your application(s) until those dependent libraries that use Forge components are also upgraded and available for
your app to consume.

## Getting Started

Install the latest version of Forge:

```bash
npm install @tylertech/forge@latest
```

If you're using Angular, install and use the latest Angular adapter library version:

```bash
npm install @tylertech/forge-angular@latest
```

If you're using React, install and use the latest React adapter library:
```bash
npm install @tylertech/forge-react@latest
```

## Upgrade Utility

Use `npx` to run automated upgrade utility on your project to perform a migration on your project:

```bash
npx @tylertech/forge-upgrade@latest
```

If you find any areas of your code that you feel could be taken care of with the upgrade utility but weren't, please pass those instances along and we'll
try to write a migration for them!

> There is only so much that can be done in an automated fashion. You should **always** review the changes the upgrade utility made, as well as manually
> evaluate your codebase and navigate the user interface after running it to complete the upgrade and catch any errors.
>
> Additionally, when using code migrations that rewrite your source files, it's possible, and very likely, that some minor formatting will be changed. If you use a code formatter like Prettier, it is advised to run that tool on your codebase after the migration.