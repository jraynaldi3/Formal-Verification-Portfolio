# Formal Verification Portfolio 
Hi, I'm Julius Raynaldi, I've participated in Formal Verification Contests by Certora since 2023. I'm currently in 2nd place on the [Certora leaderboard](https://www.certora.com/leaderboard). Here my list of contests I participated. All of the Formal Verification done using Certora Prover by Certora.

## Project Structure
All the formal verification work can be seen under `certora` directory,
1. `certora/specs` : all formal verification specs (rules, invariants, assertions).  
2. `certora/harness` : all files that used for harnessing contract, usually to get some variable that have internal visibility.
3. `certora/confs` : all configuration files for Certora Prover runs.

## Major Projects

### Euler V2 Competition (May 2024 - Jun 2024) 
Euler V2 Competition by Cantina, total reward $1,250,000 ($100,000 for Formal Verification) 
- 1st place in coverage
- 23/27 private bug caught
- Reward : $19,377

#### Scope

| Contract                                                                                                                                                                                               | SLOC |     
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --- |
| [Borrowing.sol](https://github.com/Certora/euler-vault-cantina-fv/blob/master/src/EVault/modules/Borrowing.sol)                                                                   | 102   |
| [Governance.sol](https://github.com/Certora/euler-vault-cantina-fv/blob/master/src/EVault/modules/Governance.sol)                                                                   | 216   |
| [Liquidation.sol](https://github.com/Certora/euler-vault-cantina-fv/blob/master/src/EVault/modules/Liquidation.sol)                                                                   | 116   |
| [RiskManager.sol](https://github.com/Certora/euler-vault-cantina-fv/blob/master/src/EVault/modules/RiskManager.sol)                                                                   | 55   |
| [Vault.sol](https://github.com/Certora/euler-vault-cantina-fv/blob/master/src/EVault/modules/Vault.sol)                                                                   | 158   | 


**GitHub Repository**: https://github.com/jraynaldi3/euler-fv

**Result** : https://docs.google.com/spreadsheets/d/134AlmLXV2gbSRmsgCdK0IRU2qQtL6XhJL4uiOLayn5A/edit?gid=1970712821#gid=1970712821

---

### Uniswap V4 Competition (Sep 2024 - Oct 2024)
Uniswap V4 Competition by Cantina total Reward $2,350,000 ($100,000 for Formal Verification) 
- 4th place in coverage
- 16/18 private bug caught
- 1 low severity bug caught
- Reward : $17,881.09

#### Scope

| Contract                                                                                                                                                                                               | SLOC |     
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --- |
| [PositionManager.sol](https://github.com/Certora/uniswap-v4-periphery-cantina-fv/blob/master/src/PositionManager.sol)                                                                   | 250   |
| [V4Router.sol](https://github.com/Certora/uniswap-v4-periphery-cantina-fv/blob/master/src/V4Router.sol)                                                                   | 144   |

**GitHub Repository**: https://github.com/jraynaldi3/uniswap-v4-periphery-cantina-fv

**Result** : https://docs.google.com/spreadsheets/d/1aFzgWYUJJKTUdRmsoYFV7s6RaAWYUZyoOV1ytIX2EVc/edit?gid=1970712821#gid=1970712821

---

### Aave GHOToken ( Sep 2023 - Oct 2023)
Aave GHOToken competition by Certora, total Prize Pool $40,000 USDC 
- 2nd Place in coverage
- 27/37 private bug caught
- Reward : $4,925.77


#### Scope

| Contract                                                                                                                                                                                               | SLOC |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---- | 
| [src/contracts/gho/GhoToken.sol](https://github.com/Certora/gho-competition/tree/certora/competition/src/contracts/gho/GhoToken.sol)                                                                   | 75   |
| [src/contracts/facilitators/flashMinter/GhoFlashMinter.sol](https://github.com/Certora/gho-competition/tree/certora/competition/src/contracts/facilitators/flashMinter/GhoFlashMinter.sol)             | 152  |
| [src/contracts/facilitators/aave/tokens/GhoAToken.sol](https://github.com/Certora/gho-competition/tree/certora/competition/src/contracts/facilitators/aave/tokens/GhoAToken.sol)                       | 133  |
| [src/contracts/facilitators/aave/tokens/GhoVariableDebtToken.sol](https://github.com/Certora/gho-competition/tree/certora/competition/src/contracts/facilitators/aave/tokens/GhoVariableDebtToken.sol) | 306  |


**GitHub Repository**: https://github.com/jraynaldi3/gho

**Result** (*Note: To Read this result Fail means rules caught bug) : https://docs.google.com/spreadsheets/d/1bOi5IYGPQTPQ9PzsqyJm81kaCkqFXC9qAcv1xtoB9_U/edit?gid=1970712821#gid=1970712821

---
## Other Projects
| Name | Contest Page | Total FV Prize | Rewards | GitHub Repo | Result |
| ---- | --- | --- | --- | --- | --- | 
| Aquarius | [cantina](https://cantina.xyz/code/990ce947-05da-443e-b397-be38a65f0bff/overview) | $20,000 | $1,734.12 | https://github.com/jraynaldi3/aquarius-cantina-fv | [result](https://docs.google.com/spreadsheets/d/1fNR_A6-KsWLqw1SI9RhE_O_gi3aU8ehvWzCIYJ9MZAA/edit?gid=1970712821#gid=1970712821) |
| Blend | [C4](https://github.com/code-423n4/2025-02-blend) | $20,000 | $2,171.95 | https://github.com/jraynaldi3/2025-02-blend-fv | [result](https://docs.google.com/spreadsheets/d/1g0_RmhGVQJeQvn5vrAfhew-0hjq0iT0TO8OgsYPmfAg/edit?gid=1970712821#gid=1970712821) |
| Silo | [Cantina](https://cantina.xyz/code/18f1e37b-9ac2-4ba9-b32e-50344500c1a7/overview) | $100,000 | $3,406.82 | https://github.com/jraynaldi3/silo-v2-cantina-fv | [result](https://docs.google.com/spreadsheets/d/1libTv86GVO0MKF9gl-4PRoVXPtp_6xEmss0HT0ZNIdo/edit?pli=1&gid=1970712821#gid=1970712821) |
| Tokemak | [Certora](https://github.com/Certora/tokemak-v2-core-fv) | $18,000 | $1,753.33 | https://github.com/jraynaldi3/tokemak-v2-core-fv | [result](https://docs.google.com/spreadsheets/d/10qRTmvjmNyVbIyy3lG-OTMKL5KUK_RGV5MOaOjSs4jQ/edit?gid=1970712821#gid=1970712821)|
| Badger | [C4](https://code4rena.com/reports/2023-10-badger) | $30,000 | $2,822 | https://github.com/jraynaldi3/badger-fv | [result](https://docs.google.com/spreadsheets/d/1-O1hELSE3wi0WzvQI2w--0GlilCJTFGpVTRXIQsyFAk/edit?gid=1970712821#gid=1970712821)|
| GMX | [C4](https://code4rena.com/reports/2023-08-gmx-fv) | $40,000 | $1,043.93 | https://github.com/jraynaldi3/gmx-fv | [result](https://docs.google.com/spreadsheets/d/1rd51MXMtwMKPUxvzdIWZh4ysL-AgJqKF4mPsGuzSp-k/edit?gid=2002152333#gid=2002152333)

## Summary

- Participated in **12 formal verification contests** (Certora, Cantina, Code4rena)  
- Verified **>20 smart contracts**, totaling thousands of SLOC  
- Earned **62,802** in total verification rewards

## Contact Me
- E-mail : jraynaldi3@gmail.com
- X : [juliusraynaldi](https://x.com/juliusraynaldi)
