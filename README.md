An automated bot for interacting with the Ekox protocol on Hoodi network, supporting deposit, withdraw, and claim operations.

## Features

- **Multi-Wallet Support**: Manage multiple wallets simultaneously
- **Deposit ETH**: Stake ETH to receive exETH
- **Withdraw exETH**: Convert exETH back to ETH
- **Claim**: Claim unlocked withdrawals
- **Daily Run Mode**: Automated cycling through deposit, withdraw, and claim operations

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Private keys for wallets you want to use
- ETH on Hoodi network

## Installation

1. Clone the repository:
```bash
git clone https://github.com/vikitoshi/ekox-auto-bot.git
cd ekox-auto-bot
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```bash
touch .env
```

4. Add your private keys to the `.env` file:
```env
PRIVATE_KEY_1=your_first_private_key_here
PRIVATE_KEY_2=your_second_private_key_here
PRIVATE_KEY_3=your_third_private_key_here
```

**Note**: You can add as many private keys as needed. Use the format `PRIVATE_KEY_X` where X is a number.

## Usage

Run the bot:
```bash
node index.js
```

### Menu Options

1. **Deposit**: Deposit ETH to receive exETH
   - Enter amount per transaction (e.g., 0.01)
   - Specify number of transactions per wallet

2. **Withdraw**: Convert exETH back to ETH
   - Enter amount per transaction (e.g., 0.001)
   - Specify number of transactions per wallet
   - Note: Withdrawals have a ~25 minute unlock period

3. **Claim**: Claim unlocked withdrawals
   - Specify number of claims to attempt per wallet

4. **Daily Run**: Automated cycle mode
   - Configure deposit amount
   - Configure withdraw amount
   - Set number of cycles to run
   - Bot automatically handles: Deposit → Wait → Withdraw → Wait 1 min → Claim

5. **Exit**: Close the application

## Configuration

### RPC Endpoint
The bot uses the Hoodi network RPC:
```
https://rpc.hoodi.ethpandaops.io
```

### Contract Addresses
- **Deposit Contract**: `0x9E2DDb3386D5dCe991A2595E8bc44756F864C6E3`
- **Withdraw Contract**: `0x1D150609EE9EdcC6143506Ba55A4FAaeDd562Cd9`
- **exETH Token**: `0x4d38Bd670764c49Cce1E59EeaEBD05974760aCbD`

## Important Notes

⚠️ **Security Warnings**:
- Never share your `.env` file or private keys
- Keep your private keys secure
- Test with small amounts first

⏱️ **Timing**:
- Withdrawals require ~25 minutes to unlock before claiming
- Daily Run mode includes automatic waiting periods

💡 **Tips**:
- Monitor gas prices on the network
- Ensure sufficient ETH balance for gas fees
- Check balances regularly using the header display

## Dependencies

- `ethers`: Ethereum library (supports v5 and v6)
- `dotenv`: Environment variable management
- `readline`: Interactive CLI interface

## Troubleshooting

### "No PRIVATE_KEY_* found in .env"
- Ensure your `.env` file exists and contains private keys
- Check the format: `PRIVATE_KEY_1=0x...`

### "Insufficient ETH" error
- Your wallet doesn't have enough ETH for the transaction
- Check your balance in the header display

### "Invalid private key" error
- Verify your private key format in `.env`
- Private keys should start with `0x`

### Claim fails
- Withdrawal may not be unlocked yet (wait ~25 minutes)
- The request index might not exist

## License

This project is open source and available under the MIT License.

## Disclaimer

This bot is provided as-is for educational and automation purposes. Use at your own risk. Always verify transactions and understand the protocols you're interacting with. The authors are not responsible for any losses incurred through the use of this bot.

## Support

For issues and questions:
- Open an issue on [GitHub](https://github.com/vikitoshi/ekox-auto-bot/issues)
- Review the code documentation
- Check transaction hashes on a block explorer

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

**Repository**: https://github.com/vikitoshi/ekox-auto-bot.git
