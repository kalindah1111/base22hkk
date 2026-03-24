# base22hkkimport time
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Detecting new wallets...\n")

    seen_wallets = set()
    last_block = w3.eth.block_number

    while True:
        try:
            current_block = w3.eth.block_number

            if current_block > last_block:

                for block_num in range(last_block + 1, current_block + 1):

                    block = w3.eth.get_block(block_num, full_transactions=True)

                    for tx in block.transactions:

                        sender = tx["from"]

                        if sender not in seen_wallets:
                            seen_wallets.add(sender)

                            print("🆕 New wallet seen")
                            print("Address:", sender)
                            print("Block:", block_num)
                            print("Tx:", tx.hash.hex())
                            print()

                last_block = current_block

            time.sleep(2)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
