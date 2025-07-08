`EntityRepository` declares `EntityManger` getter method to trigger `EntityManger` usage during code generation:

```java
public interface EntityRepository<E, PK extends Serializable> {
    EntityManager entityManager();
}
```

Given the following repository:

```java
public interface FooBRepository extends EntityRepository<FooB, Long> {
    @Find
    FooB findById_UNUSED(Long id);
}
```

generated repository code is as follows:

```java
@Dependent
@Generated("org.hibernate.processor.HibernateProcessor")
public class FooBRepository_ implements FooBRepository {

	@Override
	public List<FooB> findAll() {
		var _builder = entityManager.getEntityManagerFactory().getCriteriaBuilder();
		var _query = _builder.createQuery(FooB.class);
		var _entity = _query.from(FooB.class);
		_query.where(
		);
		return entityManager.createQuery(_query)
				.getResultList();
	}
	
	protected final @Nonnull EntityManager entityManager;
	
	@Inject
	public FooBRepository_(@Nonnull EntityManager entityManager) {
		this.entityManager = entityManager;
	}
	
	@Override
	public @Nonnull EntityManager entityManager() {
		return entityManager;
	}
	
	@Override
	public FooB findById_UNUSED(@Nonnull Long id) {
		if (id == null) throw new IllegalArgumentException("Null id");
		var _result = entityManager.find(FooB.class, id);
		if (_result == null) throw new ObjectNotFoundException((Object) id, "org.example.moduleb.FooB");
		return _result;
	}
	
	@Override
	public List<FooB> findAll(Page arg0) {
		var _builder = entityManager.getEntityManagerFactory().getCriteriaBuilder();
		var _query = _builder.createQuery(FooB.class);
		var _entity = _query.from(FooB.class);
		_query.where(
		);
		return entityManager.createQuery(_query)
				.setFirstResult(arg0.getFirstResult())
				.setMaxResults(arg0.getMaxResults())
				.getResultList();
	}
}
```

This works as expected.

However, when I add a qualifier annotation to the `EntityManger` getter method as follows:

```java
public interface FooBRepository extends EntityRepository<FooB, Long> {

    @Find
    FooB findById_UNUSED(Long id);

    @Override
    @FooBQualifier
    EntityManager entityManager();

}
```

generated repository code changes as follows:

```diff
--- FooBRepository_OK.java	2025-07-08 11:17:20.970258968 +0300
+++ FooBRepository_BROKEN.java	2025-07-08 11:16:58.362956452 +0300
@@ -22,24 +22,24 @@
 	 **/
 	@Override
 	public List<FooB> findAll() {
-		var _builder = entityManager.getEntityManagerFactory().getCriteriaBuilder();
+		var _builder = entityManager.getFactory().getCriteriaBuilder();
 		var _query = _builder.createQuery(FooB.class);
 		var _entity = _query.from(FooB.class);
 		_query.where(
 		);
-		return entityManager.createQuery(_query)
+		return entityManager.createSelectionQuery(_query)
 				.getResultList();
 	}
 	
-	protected final @Nonnull EntityManager entityManager;
+	protected final @Nonnull @org.example.moduleb.FooBQualifier EntityManager entityManager;
 	
 	@Inject
-	public FooBRepository_(@Nonnull EntityManager entityManager) {
+	public FooBRepository_(@Nonnull @org.example.moduleb.FooBQualifier EntityManager entityManager) {
 		this.entityManager = entityManager;
 	}
 	
 	@Override
-	public @Nonnull EntityManager entityManager() {
+	public @Nonnull @org.example.moduleb.FooBQualifier EntityManager entityManager() {
 		return entityManager;
 	}
 	
@@ -63,14 +63,13 @@
 	 **/
 	@Override
 	public List<FooB> findAll(Page arg0) {
-		var _builder = entityManager.getEntityManagerFactory().getCriteriaBuilder();
+		var _builder = entityManager.getFactory().getCriteriaBuilder();
 		var _query = _builder.createQuery(FooB.class);
 		var _entity = _query.from(FooB.class);
 		_query.where(
 		);
-		return entityManager.createQuery(_query)
-				.setFirstResult(arg0.getFirstResult())
-				.setMaxResults(arg0.getMaxResults())
+		return entityManager.createSelectionQuery(_query)
+				.setPage(arg0)
 				.getResultList();
 	}
```


This causes the following compile error:
```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.14.0:compile (default-compile) on project module-b-ejb: Compilation failure: Compilation failure: 
[ERROR] /hiberspike-data/examples/multi-em-ear/module-b-ejb/target/generated-sources/annotations/org/example/moduleb/FooBRepository_.java:[25,45] cannot find symbol
[ERROR]   symbol:   method getFactory()
[ERROR]   location: variable entityManager of type @org.example.moduleb.FooBQualifier jakarta.persistence.EntityManager
[ERROR] /hiberspike-data/examples/multi-em-ear/module-b-ejb/target/generated-sources/annotations/org/example/moduleb/FooBRepository_.java:[66,45] cannot find symbol
[ERROR]   symbol:   method getFactory()
[ERROR]   location: variable entityManager of type @org.example.moduleb.FooBQualifier jakarta.persistence.EntityManager
```

The error happens because the generated code calls `getFactory()` which is a `org.hibernate.Session` method, but the field in the generated code is typed `EntityManager`.

The problem comes from [this line in `org/hibernate/processor/annotation/AbstractAnnotatedMethod.java`](https://github.com/hibernate/hibernate-orm/blob/main/tooling/metamodel-generator/src/main/java/org/hibernate/processor/annotation/AbstractAnnotatedMethod.java#L47):

```java
    boolean isUsingEntityManager() {
        return ENTITY_MANAGER.equals(sessionType);
    }
```
where `ENTITY_MANAGER` is
```java
    public static final String ENTITY_MANAGER = "jakarta.persistence.EntityManager";
```

The simple fix is as follows:
```diff
--- a/hibernate-orm/tooling/metamodel-generator/src/main/java/org/hibernate/processor/annotation/AbstractAnnotatedMethod.java   (revision 9bfabbdd84d80761e0a832af05c4159866832df8)
+++ b/hibernate-orm/tooling/metamodel-generator/src/main/java/org/hibernate/processor/annotation/AbstractAnnotatedMethod.java   (date 1751969661756)
@@ -47,7 +47,7 @@
    }

    boolean isUsingEntityManager() {
-       return ENTITY_MANAGER.equals(sessionType);
+       return sessionType.contains(ENTITY_MANAGER);
    }

    boolean isUsingStatelessSession() {
```

However, the problem is actually more nuanced. jpamodelgen generates the qualifier annotations only if the `TYPE_USE` element type is present in the annotation target:
```java
@Target({ElementType.TYPE_USE, ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface FooBQualifier {
}
```

But using `TYPE_USE` is non-standard and CDI containers are not required to support the `TYPE_USE` qualifier according to the specification:

> A qualifier type is a Java annotation defined as `@Retention(RUNTIME)`. Typically a qualifier type is defined as `@Target({METHOD, FIELD, PARAMETER, TYPE})`.

So `TYPE_USE` should not be used and a patch that adds logic to copy CDI qualifier annotations from the resource accessor method to the injection point is needed.
