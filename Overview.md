Welcome to the overview page! This page describes some of the core features of Waffle.

## Commands, Tasks, and Recipes
Waffle is mainly a task runner, of sorts. The goal is to allow projects to provide some sort of configuration that allows Waffle to take over the heavy lifting of everyday tasks such as setting up a local environment, or applying security updates.

Under the hood, Waffle uses Symfony Console. However, Waffle breaks things down into three categories: Commands, Tasks, and Recipes.

### Commands
Commands provide core capabilities (such as the `help` or `list` commands) or can take effect globally on the system (such as the `self-update` or `iterate` commands).

**Commands cannot be overidden**

### Tasks
Tasks are single units of work. The goal is to make tasks simple and reusable so that they can be chained together (see Recipes below).

Tasks can be overridden by custom tasks defined in `.waffle.yml`.

### Recipes
Recipes are collections of `Tasks`. Recipes can use default or overridden tasks. Recipes can provide input arguments to tasks as well.

Recipes can be overridden by `Tasks` **or** custom recipes defined in `.waffle.yml`.
