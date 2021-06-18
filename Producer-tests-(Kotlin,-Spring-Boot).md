# What to use

https://mvnrepository.com/artifact/au.com.dius.pact.provider/junit5spring

`testImplementation("au.com.dius.pact.provider:junit5spring:4.2.6")`

# How to write producer tests

A very simplistic example (we could add this to this repo's codebase and make it run nightly to demonstrate working code):

```kt
import au.com.dius.pact.provider.junit5.PactVerificationContext
import au.com.dius.pact.provider.junitsupport.Provider
import au.com.dius.pact.provider.junitsupport.State
import au.com.dius.pact.provider.junitsupport.loader.PactBroker
import au.com.dius.pact.provider.spring.junit5.PactVerificationSpringProvider
import org.junit.jupiter.api.TestTemplate
import org.junit.jupiter.api.extension.ExtendWith
// spring imports not added

@PactBroker
@Provider("your-provider-name")
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.DEFINED_PORT)
@ActiveProfiles("test", "local")
class PactTest {
  @TestTemplate
  @ExtendWith(PactVerificationSpringProvider::class)
  fun pactVerificationTestTemplate(context: PactVerificationContext) {
    context.verifyInteraction()
  }

  @State(
    "a state in your contract",
    "another state that needs the same behaviour",
  )
  fun `describing this state`() {
    // setup the state according to expectations
  }
}
```

# How to run and publish the verification results

**Requires**:
- pact broker host
- pact broker username
- pact broker password
- consumer tag(s) used to verify

**Steps**:
1. Run the Junit tests
1. TBD

# How to configure which consumer tags to use

TBD

## Example

Test code: https://github.com/ministryofjustice/hmpps-interventions-service/tree/b5721ed94e2a2966eb66312eba22d49f7bcc9dc9/src/test/kotlin/uk/gov/justice/digital/hmpps/hmppsinterventionsservice/integration/pact