```sh
git clone https://github.com/hibernate/hibernate-orm.git
cd hibernate-orm
git checkout 6.6
cat << EOF > jpamodelgen.patch
diff --git a/tooling/metamodel-generator/src/main/java/org/hibernate/processor/annotation/AbstractAnnotatedMethod.java b/tooling/metamodel-generator/src/main/java/org/hibernate/processor/annotation/AbstractAnnotatedMethod.java
index 2d201cadbb..26ed0b458e 100644
--- a/tooling/metamodel-generator/src/main/java/org/hibernate/processor/annotation/AbstractAnnotatedMethod.java
+++ b/tooling/metamodel-generator/src/main/java/org/hibernate/processor/annotation/AbstractAnnotatedMethod.java
@@ -47,7 +47,7 @@ public abstract class AbstractAnnotatedMethod implements MetaAttribute {
        }
 
        boolean isUsingEntityManager() {
-               return ENTITY_MANAGER.equals(sessionType);
+               return sessionType.contains(ENTITY_MANAGER);
        }
 
        boolean isUsingStatelessSession() {
EOF
```
Use the following value for `hibernate.jpamodelgen.version` in `examples/multi-em-ear/pom.xml`:
```
cat gradle/version.properties | cut -d= -f2
```