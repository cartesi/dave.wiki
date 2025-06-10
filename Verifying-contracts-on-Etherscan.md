After deploying the smart contracts to a network, you might want to verify them on the network's preferred block explorer. This wiki page shows how to verify the contracts on Etherscan, the main block explorer for Ethereum Mainnet and its testnets.

## PRT "core" contracts

This section focuses on the `prt/contracts` project.

1. Write the deployments to `deployments/$CHAIN_ID`.

```sh
pnpm cannon inspect cartesi-prt-multilevel:$VERSION \
    --chain-id $CHAIN_ID \
    --write-deployments deployments/$CHAIN_ID
```

2. Create the following Bash script.

```bash
#!/usr/bin/env bash

set -euo pipefail

[[ $# -ge 1 ]] || (>&2 printf "Usage: $0 <chain_id> [<deployments_dir>]\nIf <deployments_dir> is unspecified, uses 'deployments/<chain_id>'\n" && exit 1)

chain_id=$1
deployments_dir=${2:-deployments/$chain_id}

# Ordered list of contracts
contracts=(
    RiscVStateTransition
    CmioStateTransition
    CartesiStateTransition
    TopTournament
    TopTournamentFactory
    MiddleTournament
    MiddleTournamentFactory
    BottomTournament
    BottomTournamentFactory
    CanonicalTournamentParametersProvider
    MultiLevelTournamentFactory
)

for contract in "${contracts[@]}"; do
    json_file="$deployments_dir/$contract.json"

    [[ -f "$json_file" ]] || (>&2 echo "JSON file not found for $contract." && exit 1)

    address=$(jq -r '.address' "$json_file")

    [[ "$address" =~ ^0x[0-9a-fA-F]{40}$ ]] || (>&2 echo "Address for $contract is ill-formed: '$address'." && exit 1)

    echo "🔍 Verifying $contract at $address..."

    constructor_args=$(jq -r '.constructorArgs // empty' "$json_file")

    if [[ -n "$constructor_args" && "$constructor_args" != "null" ]]; then
        # Parse arguments into bash array
        mapfile -t args < <(jq -r '.constructorArgs[]' "$json_file")

        if [[ ${#args[@]} -eq 0 ]]; then
            # Empty array — treat as no constructor args
            forge verify-contract "$address" "$contract" \
                --chain-id "$chain_id"
        else
            # Not all contracts receive just addresses
            if [[ "$contract" == CanonicalTournamentParametersProvider ]]; then
                types="uint64,uint64"
            else
                # Build type list assuming all are addresses
                types=$(printf 'address,%.0s' "${args[@]}")
                types=${types%,}  # remove trailing comma
            fi

            # Encode args using cast
            abi_encoded=$(cast abi-encode "constructor($types)" "${args[@]}")

            forge verify-contract "$address" "$contract" \
                --chain-id "$chain_id" \
                --constructor-args "$abi_encoded"
        fi
    else
        # No constructorArgs field
        forge verify-contract "$address" "$contract" \
            --chain-id "$chain_id"
    fi
done
```

3. Run the Shell script while setting the Etherscan API key environment variable.

```sh
ETHERSCAN_API_KEY=deadbeefdeadbeefdeadbeef ./verify.sh $CHAIN_ID
```

## PRT "for Cartesi Rollups" contracts

1. Similar to the previous section, export the deployment artifacts.

```sh
pnpm cannon inspect cartesi-dave-consensus-factory:$VERSION \
    --chain-id $CHAIN_ID \
    --write-deployments deployments/$CHAIN_ID
```

2. Create the following Bash script.

```bash
#!/usr/bin/env bash

set -euo pipefail

[[ $# -ge 1 ]] || (>&2 printf "Usage: $0 <chain_id> [<deployments_dir>]\nIf <deployments_dir> is unspecified, uses 'deployments/<chain_id>'\n" && exit 1)

chain_id=$1
deployments_dir=${2:-deployments/$chain_id}

# Ordered list of contracts
contracts=(
    DaveConsensusFactory
)

for contract in "${contracts[@]}"; do
    json_file="$deployments_dir/$contract.json"

    [[ -f "$json_file" ]] || (>&2 echo "JSON file not found for $contract." && exit 1)

    address=$(jq -r '.address' "$json_file")

    [[ "$address" =~ ^0x[0-9a-fA-F]{40}$ ]] || (>&2 echo "Address for $contract is ill-formed: '$address'." && exit 1)

    echo "🔍 Verifying $contract at $address..."

    constructor_args=$(jq -r '.constructorArgs // empty' "$json_file")

    if [[ -n "$constructor_args" && "$constructor_args" != "null" ]]; then
        # Parse arguments into bash array
        mapfile -t args < <(jq -r '.constructorArgs[]' "$json_file")

        if [[ ${#args[@]} -eq 0 ]]; then
            # Empty array — treat as no constructor args
            forge verify-contract "$address" "$contract" \
                --chain-id "$chain_id"
        else
            # Build type list assuming all are addresses
            types=$(printf 'address,%.0s' "${args[@]}")
            types=${types%,}  # remove trailing comma

            # Encode args using cast
            abi_encoded=$(cast abi-encode "constructor($types)" "${args[@]}")

            forge verify-contract "$address" "$contract" \
                --chain-id "$chain_id" \
                --constructor-args "$abi_encoded"
        fi
    else
        # No constructorArgs field
        forge verify-contract "$address" "$contract" \
            --chain-id "$chain_id"
    fi
done
```

3. Run it while setting the Etherscan API key environment variable.

```sh
ETHERSCAN_API_KEY=deadbeefdeadbeefdeadbeef ./verify.sh $CHAIN_ID
```