### RCT / Bulletproofs
- `rct::RangeProofPaddedBulletproof`
- `HF_VERSION_SMALLER_BP` Bulletproofs v2 (required for v11+)

### Fees
```
uint64_t wallet2::get_base_fee() const
{
  if(m_light_wallet)
  {
    if (use_fork_rules(HF_VERSION_PER_BYTE_FEE))
      return m_light_wallet_per_kb_fee / 1024;
    else
      return m_light_wallet_per_kb_fee;
  }
  bool use_dyn_fee = use_fork_rules(HF_VERSION_DYNAMIC_FEE, -720 * 1);
  if (!use_dyn_fee)
    return FEE_PER_KB;

  return get_dynamic_base_fee_estimate();
}
HF_VERSION_PER_BYTE_FEE = 8 // after version 8
FEE_PER_KB = 2000000000
```

### Send Transaction
1. gather destination address
1. gather amount
1. gather fake output count/mixins (min of 4)
1. get unspent outputs from wallet
1. approximate fee
1. check unlocked balances from sending subaddress
1. pick preferred inputs (from unused outputs) (RCT thing)
1. for destination address/amount find unused output(s)
1. should have input(s) -> destout & change out (back to self)
1. gather random outs (from blockchain / openmonero)
1. 

