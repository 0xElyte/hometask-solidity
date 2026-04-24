# TL;DR

- **What I changed:** Replaced the fixed `HOUSE_EDGE` constant with a new internal pure helper `calculateHouseEdgePercent()` function that calculates the `houseEdgeFee` based on the Required Logic stated. All uses of the `HOUSE_EDGE` constant in `placeBet` were replaced with calls to this function.
- **Why the change is safe:** `calculateHouseEdgePercent` enforces `markedCount >= 1 && markedCount <= 6` using require. The net `betAmount` is now the correctly calculated amount and it automatically reflects in `settleBets()` refund calculation.
- **Edge cases considered:**
  - Guarding against invalid `markedCount`.
  - Use of `calculateHouseEdgePercent(markedCount)` instead of `HOUSE_EDGE` for dynamic fee correctness.

---

## More Details

PRE: - I inspected the Gitlab repo, went through the README and scanned through the contracts to get a quick high-level overview of the entire codebase and its Implementations.

1. Cloned the repo and ran `npm install`.
2. Read `Instructions.md` file to understand the Task at hand. Task says to "Implement dynamic house edge logic in `EthexLoto` and make all tests in `test/CandidateDynamicHouseEdge.test.js` pass". The Required Logic I need to ensure, as stated, is the house edge computation.
3. Ran `npx truffle test test/CandidateDynamicHouseEdgeTests.js` so I can see the current failing test.
4. Encountered an Error: Cannot find module 'request'. Fixed that with `npm install request`.
5. Re-ran the test and got a successful fail. The Errors:

```
1) Contract: Candidate Task - Dynamic House Edge
    routes house fee for every marked cell count from 1 to 6:

    1-cell house fee mismatch
    + expected - actual

    -1000000000000000
    +1200000000000000

2) Contract: Candidate Task - Dynamic House Edge
    uses dynamic house edge in expired bet refund:

    refund should use dynamic house edge
    + expected - actual

    -8000000000000000
    +7800000000000000
```

6. Tackling `Instructions.md`'s Criteria 1, which corresponds to the above error `1). routes house fee for every marked cell count from 1 to 6`.
   - Went into `CandidateDynamicHouseEdgeTest.js` and search-located `routes house fee...` test suite.
   - `combinations` shows there are 6 marked cells.
   - `before` captures the house contracts' ETH balance before the routing loop runs (as Big Number).
   - `for` loop places a bet on each combination, sending the 16-bytes random Id and the encoded `bet` combination as the `params` argument to `placeBet()` (`EthexLoto.sol`).
   - `jackpotFee`: By `Instructions.md`, `JACKPOT_PERCENT` (and every jackpot calcs) is to be kept unchanged, so that is good to go.
   - `houseEdgeFee`: looking at the value of the `HOUSE_EDGE` constant, it is set to `10` which is wrong. It should be dynamically calculated based on the marked counts (as already stated). Added a function `calculateHouseEdgePercent()` in `EthexLoto.sol`. This simply used the calculation logic in `Instructions.md` (Required Logic), and also ensure `markedCount` is valid (1 - 6). Then replaced the `HOUSE_EDGE` constants in the `placeBet` function.

     Another issue, `markedCount` is blank (defaulting to 0). This is the parameter to pass into the new function. It is being set after the fee calculation. I just copied that and re-used it above (before) the calculation (and discard the others), changing `betAmount` to the direct `msg.value`.
   - Ran the test `npx truffle test test/CandidateDynamicHouseEdgeTests.js` to see the change effect on the suite, and boom, we get all `CandidateDynamicHouseEdgeTests.js` passings. This also settles `settleBets`.