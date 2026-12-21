# AI File Quality Agent

A Copilot agent prototype for checking business files for missing
information, inconsistent values, and calculation errors.

## Try it

Copy the [agent instructions](agent-instructions.md) into your Copilot agent.
Upload the [sample CSV](examples/sample-orders.csv) and ask for a quality check.

## Expected result

The agent should flag order B002. The recorded total is 65,
but 3 units at 20 each should total 60.
