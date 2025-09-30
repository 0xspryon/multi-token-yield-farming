1. Unexpected pattern of having the YieldFarmToken deployed outside of the MultiTokenYieldFarm and
   thus, it's not the owner of the `YieldFarmToken` but rather have to manually be set as the minter
   of the latter.
2. How do we calculate the bonus rewards
3. The bonus rewards looks to be using the same mechanism as the `rewardDebt` but is missing it's corresponding `accRewardPerShare`
4. Can I refer the same user 3 times if he stakes 3 times?
5. for bonus rewards, when do we start timing for bonus rewards to be distributed?
6. What if a pool gets created without any bonus rewards but later on this gets enabled on the pool,
   how do we know from when reward distributions should be calculated against?

#### Invariant

1. The `lastRewardBlock` of any pool should never be less than `startBlock`
2. `uint256 pending = ((user.amount * pool.accRewardPerShare) / 1e12) - user.rewardDebt;`
   At any point in time, `(user.amount * pool.accRewardPerShare) / 1e12` >= `user.rewardDebt`
   Failure of which will result in a DOS of the deposit method
3. Can we end up in a situation where, for my stakes, I have earned more rewards than is currently available in the protocol balance?
   How can the protocol make me whole in such a case?
4. deposit withdraw round trip should result in withdrawing the deposit amount minus the corresponding deposit and withdrawal fees

### Breaking the contract

1. My rewards should be proportional to the amount staked and the duration staked. Not more, not less.
2. If there are fees, user's withdrawing should pay the fees.
3. can I deposit without a balance change?
4. can I withdraw that which I didn't deposit?
5. can I withdraw without a balance change?
