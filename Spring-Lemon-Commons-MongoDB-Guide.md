`spring-lemon-commons-mongo` includes _spring-lemon-commons-reactive_ and adds _Spring Data MongoDB Reactive_ to it. It comes with a couple of features, discussed below.

## AbstractDocument

`AbstractDocument` is a base document class, with support for [auditing](https://docs.spring.io/spring-data/commons/docs/current/reference/html/#auditing), [optimistic locking](https://www.byteslounge.com/tutorials/jpa-entity-versioning-version-and-optimistic-locking), and [permission evaluation](https://github.com/naturalprogrammer/spring-lemon/wiki/Spring-Lemon-Commons-Guide#lemonpermissionevaluator). When you need any of these features in an entity, inherit that from this one.

## How to ensure that some data being updated isn't stale

`LecmUtils.ensureCorrectVersion` can be used for ensuring some data isn't stale, particularly after an edit request received from front-end. Check out how it's used when editing a user, in `LemonReactiveService.updateUser`.