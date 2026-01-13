# Connection lifecycle guide

This guide describes a practical lifecycle for integrating Coinbase Wallet SDK in a web app.

## Recommended lifecycle

1. **Initialize the SDK**
2. **Create a provider**
3. **Connect (request accounts)**
4. **Subscribe to provider events**
5. **Handle account / chain changes**
6. **Handle disconnect**
7. **Cleanup listeners on teardown**
8. **Optional: reconnect on refresh**

## Example lifecycle (pseudo-code)

```ts
// 1) Initialize SDK
const sdk = new CoinbaseWalletSDK({ appName: "My Dapp" });

// 2) Create provider
const provider = sdk.makeWeb3Provider();

// 3) Connect
const accounts = await provider.request({ method: "eth_requestAccounts" });

// 4) Subscribe to events
const onConnect = (info: any) => {
  // Update app state: connected = true
};

const onDisconnect = (err: any) => {
  // Reset app state: connected = false, accounts = [], chainId = null
  // Clear any cached session state owned by your app
};

const onAccountsChanged = (nextAccounts: string[]) => {
  // Update app state: accounts = nextAccounts
  // If nextAccounts is empty, treat as disconnected
};

const onChainChanged = (nextChainId: string) => {
  // Update app state: chainId = nextChainId
};

provider.on("connect", onConnect);
provider.on("disconnect", onDisconnect);
provider.on("accountsChanged", onAccountsChanged);
provider.on("chainChanged", onChainChanged);

// 5) Cleanup (important for SPAs)
function cleanup() {
  provider.removeListener("connect", onConnect);
  provider.removeListener("disconnect", onDisconnect);
  provider.removeListener("accountsChanged", onAccountsChanged);
  provider.removeListener("chainChanged", onChainChanged);
}
