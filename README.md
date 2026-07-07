# b54
from defillama import DefiLlama

client = DefiLlama()

chains = client.get_chains()

for chain in chains:
    if chain["name"] in ["Ethereum", "Base"]:
        print(chain["name"], chain["tvl"])
