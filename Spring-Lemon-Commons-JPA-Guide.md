`spring-lemon-commons-jpa` includes _spring-lemon-commons-web_ and adds Spring Data JPA to it. It comes with a couple of features, discussed below.

## LemonEntity

`LemonEntity` is a base JPA entity class, with support for [auditing](https://docs.spring.io/spring-data/commons/docs/current/reference/html/#auditing), [optimistic locking](https://www.byteslounge.com/tutorials/jpa-entity-versioning-version-and-optimistic-locking), and [permission evaluation](https://github.com/naturalprogrammer/spring-lemon/wiki/Spring-Lemon-Commons-Guide#lemonpermissionevaluator). When you need any of these features in an entity, inherit that from this one.

## How to execute some code only after successful commit

Sometimes you'll need to execute some code only after a successful database commit. For example, you should send verification mail to a user only after his registration data is committed to the database. Use `LecjUtils.afterCommit` method in such cases.

## How to ensure that some data being updated isn't stale

`LecjUtils.ensureCorrectVersion` can be used for ensuring some data isn't stale, particularly after an edit request received from front-end. Check out how it's used when editing a user, in `LemonService.updateUser`.