# Architecture tests for a Spring Boot application

Place both tests under `src/test/java` in the application's root package. Replace `com.example.app`, `Application`, and the example module name `orders` with the project's values. In a Maven reactor, run these tests where all application modules are on the test classpath.

Inspect the effective POM and dependency tree first. Use test-scoped `org.springframework.modulith:spring-modulith-starter-test`, `com.tngtech.archunit:archunit`, and the project's JUnit Jupiter setup. Use compatible versions from dependency management where available. These examples use ordinary Jupiter tests with the ArchUnit core API.

## ModuleArchitectureTest.java

Keep an explicit discovery assertion for each required module. Use its configured identifier if the project customizes module naming.

```java
package com.example.app;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;

import static org.junit.jupiter.api.Assertions.assertTrue;

class ModuleArchitectureTest {

    @Test
    void discoversOrdersAndVerifiesModuleBoundaries() {
        ApplicationModules modules = ApplicationModules.of(Application.class);

        assertTrue(modules.getModuleByName("orders").isPresent(),
                "Expected the orders module under the application root");
        modules.verify();
    }
}
```

## BoundaryArchitectureTest.java

The example assumes domain, application, web, API, and persistence packages. Tailor selectors to the architecture at adoption. For each additional adapter, check dependencies on all its siblings. Keep the test in the root package so the importer sees every module.

```java
package com.example.app;

import com.tngtech.archunit.core.domain.JavaClasses;
import com.tngtech.archunit.core.importer.ClassFileImporter;
import com.tngtech.archunit.core.importer.ImportOption;
import org.junit.jupiter.api.Test;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.classes;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noFields;

class BoundaryArchitectureTest {

    private static final JavaClasses PRODUCTION = new ClassFileImporter()
            .withImportOption(ImportOption.Predefined.DO_NOT_INCLUDE_TESTS)
            .importPackages(BoundaryArchitectureTest.class.getPackageName());

    @Test
    void domainDependsOnlyOnDomainTypesAndTheJdk() {
        classes().that().resideInAPackage("..internal.domain..")
                .should().onlyDependOnClassesThat()
                .resideInAnyPackage("java..", "..internal.domain..", "org.jspecify.annotations..")
                .because("domain logic must run independently of infrastructure")
                .check(PRODUCTION);
    }

    @Test
    void applicationUsesPortsForInfrastructure() {
        noClasses().that().resideInAPackage("..internal.application..")
                .should().dependOnClassesThat().resideInAPackage("..internal.adapter..")
                .because("use cases reach infrastructure through outbound ports")
                .check(PRODUCTION);
    }

    @Test
    void publicContractsHideImplementationTypes() {
        noClasses().that().resideInAPackage("..api..")
                .should().dependOnClassesThat().resideInAPackage("..internal..")
                .because("consumers must be able to use the API without internal types")
                .check(PRODUCTION);
    }

    @Test
    void webUsesPortsInsteadOfOtherAdapters() {
        noClasses().that().resideInAPackage("..internal.adapter.in.web..")
                .should().dependOnClassesThat()
                .resideInAnyPackage("..internal.adapter.out..", "..internal.adapter.in.event..")
                .because("web requests enter through an inbound port")
                .check(PRODUCTION);
    }

    @Test
    void entitiesStayInPersistenceAdapters() {
        classes().that().areAnnotatedWith("jakarta.persistence.Entity")
                .should().resideInAPackage("..internal.adapter.out.persistence..")
                .because("JPA mappings belong to the persistence adapter")
                .check(PRODUCTION);
    }

    @Test
    void dependenciesAreInjectedThroughConstructors() {
        noFields().should().beAnnotatedWith("org.springframework.beans.factory.annotation.Autowired")
                .orShould().beAnnotatedWith("org.springframework.beans.factory.annotation.Value")
                .orShould().beAnnotatedWith("jakarta.inject.Inject")
                .orShould().beAnnotatedWith("jakarta.annotation.Resource")
                .because("constructor parameters make required dependencies explicit")
                .check(PRODUCTION);
    }
}
```

## Verify the rules

Run `./mvnw test "-Dtest=ModuleArchitectureTest,BoundaryArchitectureTest"` and `./mvnw verify`. In PowerShell use `.\mvnw.cmd` for both commands. Check the Surefire reports for both classes and zero skipped tests.

For a rule regression test, import isolated fixtures with `ClassFileImporter.importClasses(...)`. Evaluate the same rule against an application service depending on a port and a second service depending on a persistence adapter. Assert that the former passes and the latter reports the service and adapter names. Keep these fixtures outside the production import.
