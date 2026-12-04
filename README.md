# Evidence Milestone Gate

An educational GenLayer Intelligent Contract prototype for reviewing text-based evidence against three fixed milestone criteria.

## What It Does

The contract stores three criteria and three user-submitted evidence summaries. GenLayer validators independently assess each criterion and compare the ordered `MET`, `NOT_MET`, or `UNCLEAR` results using the comparative equivalence principle.

The contract aggregates the three results:

- `ACCEPTED`: all three criteria are `MET`.
- `REVISION_REQUIRED`: at least one criterion is `NOT_MET`.
- `NEEDS_CLARIFICATION`: no criterion is `NOT_MET`, but at least one is `UNCLEAR`.

## State and Rules

The intended flow is:

`UNCONFIGURED` → `OPEN` → `SUBMITTED` → `ACCEPTED`, `REVISION_REQUIRED`, or `NEEDS_CLARIFICATION`

- `configure_task` can be called once. It stores the criteria and submitter address.
- Only the configured submitter can call `submit_evidence`.
- Evidence can be submitted in `OPEN`, `REVISION_REQUIRED`, or `NEEDS_CLARIFICATION`.
- `evaluate_submission` can be called only while the phase is `SUBMITTED`.
- If consensus is undetermined, the transaction does not update contract state.
- Configuration, submission, and evaluation events are appended to the contract history.

## Consensus

For each criterion, the leader and validators assess the supplied text independently. The comparative equivalence principle checks that the three ordered labels agree. Contract state is updated only after the evaluation transaction reaches consensus.

## Deployment

- Network: GenLayer StudioNet
- Contract address: [`0x4192EE04a11e250221ef926DB62ccfe507ACd0Bb`](https://explorer-studio.genlayer.com/address/0x4192EE04a11e250221ef926DB62ccfe507ACd0Bb)
- Deployment transaction: [View on Explorer](https://explorer-studio.genlayer.com/tx/0x577e993220e52ce083a04c672df5142689c2cff8d2f9289cb5db05e4be9f9083)

## Demonstration Run

The configured criteria were sorting test vectors:

1. Input `[3, 1, 2]`, expected output `[1, 2, 3]`
2. Input `[]`, expected output `[]`
3. Input `[2, 2, 1]`, expected output `[1, 2, 2]`

The submitted evidence consisted of text demo records for those three examples. The evaluation reached consensus and returned `MET` for all criteria, producing `ACCEPTED`.

| Step | Result | Transaction |
| --- | --- | --- |
| Configure criteria and submitter | `OPEN` | [View transaction](https://explorer-studio.genlayer.com/tx/0x780d3dad300f6971c5f7b0e74e1696514fa8a7c6d27ee1d95005ef2805652b3f) |
| Submit three demo evidence summaries | `SUBMITTED` | [View transaction](https://explorer-studio.genlayer.com/tx/0x71d5ca49e70836b6a1fc1cf2ba074887535c8903eb0aa6717fb381240d0e1fa1) |
| Evaluate submission | `MET`, `MET`, `MET`; overall `ACCEPTED` | [View transaction](https://explorer-studio.genlayer.com/tx/0x4a984a4a6460887f04d8c10dddda0ee76f4ecc9da409653285bee5d550ae3b0c) |

Read methods confirmed the final state and three history entries: `CONFIGURED`, `SUBMITTED`, and `EVALUATED`.

## Limitations

- The contract evaluates only submitted text. It does not execute or inspect code, files, or external links.
- The demo records are not proof that a sorting implementation was run or verified.
- Only the `MET` and overall `ACCEPTED` path has been tested to consensus. `REVISION_REQUIRED` and `NEEDS_CLARIFICATION` have not been verified.
- The first successful caller can configure an unconfigured instance. The contract does not restrict configuration to the deployer.
- This is an educational prototype, not a payment mechanism or official acceptance decision. Do not use it for production decisions without further review.

## Source

The deployed source will be published in `contracts/EvidenceMilestoneGateV3.py`.
