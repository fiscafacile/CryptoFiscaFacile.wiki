# Bitfinex

| Method | Deposits | Withdrawals | Exchanges | Forks |
| ---- | ---- | ---- | ---- | ---- |
| CSV | Deposit | Withdrawal | Exchange / Transfer / Settlement / Trading fees | fork credit/clear |

# Bitstamp

| Method | Deposits | Withdrawals | Exchanges |
| ---- | ---- | ---- | ---- |
| API | Deposit | Withdrawal | Trades |
| CSV | Deposit | Withdrawal | Trades |


# Bittrex

| Method | Deposits | Withdrawals | Exchanges |
| ---- | ---- | ---- | ---- |
| API | Deposit | Withdrawal | Trades (manque assets délistés) |
| CSV | | | Trades (contient les assets délistés) |

L'API et le CSV de Bittrex se complètent donc afin d'être totalement exhaustifs. La gestion des doublons entre les trades de l'API et les trades du CSV est gérée.

# Crypto.com APP

| Method | Deposits | Withdrawals | Exchanges | CashIn | CommercialRebates | Interests | Referrals | CashOut |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| CSV Crypto | crypto_deposit exchange_to_crypto_transfer admin_wallet_credited supercharger_withdrawal | crypto_withdrawal crypto_transfer crypto_to_exchange_transfer supercharger_deposit | dust_conversion interest_swap lockup_swap crypto_wallet_swap crypto_exchange viban_purchase card_top_up | crypto_purchase | referral_card_cashback card_cashback_reverted transfer_cashback transfer_cashback_reverted reimbursement reimbursement_reverted gift_card_reward pay_checkout_reward | crypto_earn_interest_paid crypto_earn_extra_interest_paid mco_stake_reward staking_reward | referral_gift referral_bonus | crypto_payment crypto_viban_exchange |

# Crypto.com Exchange

| Method | Deposits | Withdrawals | Exchanges | CommercialRebates | Interests | Referrals | Minings |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| JSON | Deposit | Withdrawal | Syndicate | Rebate on Fee paid | CRO Stake Interest / Soft Stake Interest | Trade Commission / Referral Bonus / Signup Bonus | Supercharger Reward |
| API | Deposit* | Withdrawal* | Spot Trades | | | | |
| CSV Transfers | Deposit | Withdrawal | | | | | |

*si votre clé API a les droits "Withdrawal"

# Kraken

| Method | Deposits | Withdrawals | Exchanges | Forks/Airdrop |
| ---- | ---- | ---- | ---- | ---- |
| CSV | Deposit | Withdrawal | Trades | Transfers |
| API | Deposit | Withdrawal | Trades |  |
