# Formal Verification Portfolio 
## List Of Project 
All the formal verification work can be seen under `certora` directory,
1. `certora/specs` : all formal verification specs.  
2. `certora/harness` : all files that used for harnessing contract, usually to get some variable that have internal visibility.
3. `certora/confs` : all configuration files for certora prover.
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


GitHub Repo : https://github.com/jraynaldi3/euler-fv

Result By Certora : https://docs.google.com/spreadsheets/d/134AlmLXV2gbSRmsgCdK0IRU2qQtL6XhJL4uiOLayn5A/edit?gid=1970712821#gid=1970712821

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

GitHub Repo : https://github.com/jraynaldi3/uniswap-v4-periphery-cantina-fv

Result By Certora : https://docs.google.com/spreadsheets/d/1aFzgWYUJJKTUdRmsoYFV7s6RaAWYUZyoOV1ytIX2EVc/edit?gid=1970712821#gid=1970712821

### Aave GHOToken ( Sep 2023 - Oct 2023)
Aave GHOToken competition by Certora, total Prize Pool $40,000 USDC 
- 2nd Place in coverage
- 27/37 private bug caught
- Reward : $4,925.77

#### Scope

| Contract                                                                                                                                                                                               | SLOC |     |     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---- | --- | --- |
| [src/contracts/gho/GhoToken.sol](https://github.com/Certora/gho-competition/tree/certora/competition/src/contracts/gho/GhoToken.sol)                                                                   | 75   |
| [src/contracts/facilitators/flashMinter/GhoFlashMinter.sol](https://github.com/Certora/gho-competition/tree/certora/competition/src/contracts/facilitators/flashMinter/GhoFlashMinter.sol)             | 152  |
| [src/contracts/facilitators/aave/tokens/GhoAToken.sol](https://github.com/Certora/gho-competition/tree/certora/competition/src/contracts/facilitators/aave/tokens/GhoAToken.sol)                       | 133  |
| [src/contracts/facilitators/aave/tokens/GhoVariableDebtToken.sol](https://github.com/Certora/gho-competition/tree/certora/competition/src/contracts/facilitators/aave/tokens/GhoVariableDebtToken.sol) | 306  |


GitHub Repo : https://github.com/jraynaldi3/gho

Result By Certora (*Note: To Read this result Fail means rules caught bug) : https://docs.google.com/spreadsheets/d/1bOi5IYGPQTPQ9PzsqyJm81kaCkqFXC9qAcv1xtoB9_U/edit?gid=1970712821#gid=1970712821

