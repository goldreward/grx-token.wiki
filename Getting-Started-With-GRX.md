Follow GRX on [https://goldreward.io](https://goldreward.io)

GRX Smart Contract Address: **0x219218f117DC9348b358b8471c55A073E5e0dA0b**

ABI Code: https://github.com/goldreward/grx-token/blob/master/ABI.json

Gold Reward are a great way to reward your members. GRX Token is an [ERC20](https://theethereum.wiki/w/index.php/ERC20_Token_Standard) compliant smart contract based on the ethereum network.

## Gamification Functions
Developers can interact with the GRX token contract using the ABI code provided in the repository. In addition to the default smart contract functions, the GRX token smart contract exposes the following **gamification functions**:

### reward(address _to, uint256 _value, bool locked, string data)
*    Reward a user _to with _value of GRX. 
*    Set locked to true to restrict transfer of reward to any other address other than the locker
*    Specify addition json data
   #### Return: void

### unlockReward(address addr, uint256 _value)
*    Unlock _value of GRX for address addr.
*    This can be called only by the merchant that issued the reward.
   #### Return: void

### transferReward(address _to, uint256 _value)
*    Transfer _value of GRX to address _to.
*    This can be called only by reward owner only.
   #### Return: void

## Events triggered
### Reward(msg.sender, _to, _value, data, now)
    Triggered when "reward" function is called
### Unlock(addr, msg.sender, _value)
    Triggered when "unlockReward" function is called
### Transfer(msg.sender, _to, _value)
    Triggered when "transferReward" function is called
