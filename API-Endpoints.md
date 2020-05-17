Web gets information from Emerald via the API provided by Sapphire. As such, Sapphire has endpoints related to the miner and payout services as such:

# Miner Metrics

- convertShareToHashrate(shares, difficulty, timestamp, minerId)
- computeAward(miner_hashrate, network_hashrate, block_reward)
- processData(data)
- calculateHashrates()
- calculateRewards(totalReward, poolHashrate)

# Payout Service