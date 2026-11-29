# Skill selection and evaluation

Evaluate whether an assistant can discover the appropriate skill, retrieve the guidance it needs and produce useful work.

## Selection

Provide a fresh-context assistant with skill names and activation descriptions. Present ordinary requests without naming the expected skill. Record the primary selection and any useful companions. Accept multiple relevant approaches where the task permits them. Include unrelated requests for which no skill is necessary.

The [selection cases](../../evaluations/skill-selection/cases.json) cover individual skills, overlapping purposes, combined work and unrelated controls. The [keyword fixtures](../../evaluations/skill-selection/skill-reach-queries.json) support deterministic metadata checks.

## Execution and resource loading

Evaluate the output against its source facts, audience, purpose, constraints and expected behaviour. Observe supporting-file access where the host permits that measurement. Selective access is useful when the output remains correct and complete.

## Native activation

Test an installed client using its normal discovery mechanism. Record the client version, mode, available catalogue, selected skills and resulting work. Explicit invocation, catalogue simulations and lexical routing checks measure different properties from native implicit activation.

See the [evaluation method](../../evaluations/skill-selection/method.md) and [recorded evidence](../../evaluations/skill-selection/) for experimental inputs, outputs, observations and source hashes. See [portability](portability.md) for client considerations.
