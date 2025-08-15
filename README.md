# Introduction to the new Polkadot API

> **Source**: This tutorial is based on the course "[Polkadot API: An Introduction to multi-chain](https://dotcodeschool.com/courses/papi-intro-tutorial)" by Nikos Kontakis on dotcodeschool.com.

Welcome to the first interactive tutorial of the new Polkadot API.

This is a guided tutorial intended to teach readers how to set up, use and interact with Substrate based chains by using the new Polkadot-API.

## What is the fuss about

The new Polkadot API (PAPI) is:

-  **light client first**: built on top of the new JSON-RPC spec to fully leverage the potential of light-clients;
- **delightful TypeScript support** with types and docs generated from on-chain metadata;
- **first class support** for storage reads, constants, transactions, events and runtime calls;
- **perform multiple connections** to different chains simultaneously;
- **prepare for upcoming runtime updates** by generating multiple descriptors and performing compatibility checks;
- **performant and lightweight**: ships with multiple subpaths, so dApps don't bundle unnecessary assets;
- **uses native BigInt**, instead of large BigNumber libraries;
- **leverages dynamic imports** to favour faster loading times;
- ✨ **promise-based and Observable-based APIs**: use the one that best suits your needs and/or coding style;
-  **use signers** from your browser extension, or from a private key;
- **easy integration** with PJS-based extensions.

While Polkadot API is a very interesting approach and way of interacting with Substrate based chains, I have found it quite challenging to twist my mindset from existing approaches (e.g. PolkadotJS) to installing and using Polkadot-API.

Having said that, after a few retries and with some help from the creators (Josep and Victor) I found myself loving, using it and adding it in existing and new projects.

## What this tutorial is about

This tutorial is meant for developers who want to install Polkadot-API (or aka PAPI) in a project, add correctly some chains in the project and interact with them with various ways (web socket, smoldot etc.).

In order to address this, we will set up a simple TypeScript project with the minimum needed configuration, run the basic steps needed to "integrate"/"add" (use whatever word fits you best here), the chains we need to connect to in our project and then create some sample calls.

## What this tutorial is not about

- **Not a Comprehensive Guide**: This tutorial focuses on the bare minimum needed to use the Polkadot API in a TypeScript project. It will help you set up a basic project, integrate various chains (including well-known, system chains, or those from a given chainspec), and utilize the Polkadot API.

- **Not a Substitute for Foundational Knowledge**: While this tutorial is designed to be accessible even if you have little prior experience with the Polkadot API or interactions with Substrate chains, it does not replace a basic introduction to these topics. We recommend familiarizing yourself with the fundamentals, either before or alongside this tutorial.

- **Not an All-in-One Resource**: This is a step-by-step guide aimed at helping you set up the Polkadot API in your project. It is highly recommended to refer to the official Polkadot API documentation (http://papi.how) throughout your learning process and ensure you have a basic understanding of TypeScript.

- **Not for Experts Only**: You don't need to be an expert in every topic covered here, but having some exposure to them will enhance your understanding.

This tutorial is divided into sections, each targeting specific learning goals and offering natural pause points. All content is open source and freely accessible here.

Suggestions for improvement, comments, issues, and pull requests are welcome.

Enjoy, and I hope you find this tutorial informative and valuable!

## Initialize a Basic TypeScript Project

In this step, we'll kick off our journey by setting up a basic TypeScript project where we'll explore different integration examples of the Polkadot API (or PAPI, as I'll call it from here on out—because who doesn't love saving a few keystrokes?).

While you could use other toolkits for JavaScript and TypeScript apps (like Vite or simply node), I've opted for Bun. Why? Because it's the quickest way to get a TypeScript-ready project up and running without getting bogged down in the nitty-gritty details.

Keep in mind, this tutorial is focused on showing you how to set up PAPI and work with various providers. We're not diving deep into how to set up a TypeScript project from scratch—there are plenty of resources out there for that.

Now that we've got that covered, let's jump into the first step!

**Note**: Installing Bun Before we dive in, you'll need to have Bun installed on your system. For the installation process, please follow the official Bun documentation.

From this point on, I'll assume that Bun is already installed and ready to go!

### bun init

Create an empty directory and cd into it:

```bash
$ mkdir polkadot-api-tutorial && cd polkadot-api-tutorial
```

Scaffold an empty Bun project with the interactive bun init command (Press enter to accept the default answer for each prompt):

```bash
$ bun init
```

```
bun init helps you get started with a minimal project and tries to
guess sensible defaults. Press ^C anytime to quit.

package name (polkadot-api-tutorial):
entry point (index.ts):

Done! A package.json file is saved in the current directory.
 + index.ts
 + .gitignore
 + tsconfig.json (for editor auto-complete)
 + README.md

To get started, run:
  bun run index.ts
```

Once completed the following files should appear in your structure:

- **package.json**: This file is the heart of your project's configuration. It defines the metadata for your project, including the project name, version, dependencies, scripts, and more. It's similar to the package.json file used in npm projects.
- **bun.lockb**: This is Bun's lock file, similar to package-lock.json in npm or yarn.lock in Yarn.
- **tsconfig.json**: This file is automatically generated as TypeScript is installed by default with bun (one of the reasons I chose this over other options).
- **.gitignore**: This file specifies which files and directories should be ignored by Git when committing to a repository. Purpose: It typically includes common files like node_modules/, log files, and lock files that should not be tracked in version control.
- **README.md**: The basic markdown file that is often generated as part of the project setup and (actually) is the one you are reading right now
- **index.ts**: The initial TypeScript index file (where our "entry" is), and it should read at this point the following 1 line of code: `console.log("Hello via Bun!");`

In order to make sure that everything works as expected and the project is correctly setup, feel free and run the following command:

```bash
$ bun run index.ts
```

You should see the following output:

```
Hello via Bun!
```

That's it.. our project's initial setup is ready and now we can move forward to setup Polkadot API in the project.

## Let's PAPI this...!

Now that our project is ready, we can initialize the setup for Polkadot API. I, very much, propose once again to have a look on Polkadot API's documentation (https://papi.how), but in case, you either prefer this format, or you have been there and are back, then let's go for it. :)

### PAPI installation

Of course we need, first of all, to add the polkadot-api dependency in our project. Let's do that by running:

```bash
$ bun install polkadot-api
```

That's it! The installation is all set.

Ready for the next step? We'll be configuring PAPI.

But before we dive in, it's important to get a basic understanding of how PAPI works.

### What our examples will be

Throughout this tutorial, we'll explore the following Polkadot API (PAPI) use cases for connecting to the network:

1. **Connecting to the Polkadot Relay Chain**: We'll start by using a WsProvider provided by PAPI to create a client that connects to the Polkadot relay chain's RPC server. We'll then log the finalized block number and hash as they are produced.
2. **Connecting to the People Parachain**: Next, we'll apply a similar approach to create a client that connects to the RPC server of the People system parachain. Here, we'll log specific information from an account's address.
3. **Multi-Chain Connection**: Then, we'll set up a multi-chain connection to retrieve information from both the People and Collective system chains. (...upcoming...)
4. **Using the Smoldot Provider**: Finally, we'll repeat all of the above steps using the Smoldot provider that PAPI includes, allowing us to see how it compares with the WsProvider.

You might be wondering why I'm bringing this up at this point. Here's why:

To properly configure each project with the Polkadot API, it's important to know which chains we'll be interacting with upfront. This allows us to set everything up correctly from the start.

While it's certainly possible to add new chains later if needed, for the sake of this tutorial, we'll configure everything in advance. This approach keeps things organized and helps ensure a smoother workflow.

Given the steps we'll be taking, we'll need to configure three different chains:

- The polkadot relay chain
- The people system parachain and
- The collectives parachain

### Configuring Polkadot API

Polkadot API comes with a handy bundle of chainspecs for both well-known-chains and system-chains to make your life easier.

This means you don't have to worry about finding endpoints for fetching metadata or chainspecs (which are needed for the light client). All of this is bundled right into PAPI.

As we move forward, you'll see just how helpful this can be in simplifying the setup process.

In the next step, we will find out more details about PAPI's code generation and "adding chains" functionality.

## Codegen & "adding" chains

### Some background first

To connect to a blockchain network like Polkadot, the fundamental requirement is a provider, which acts as a bridge between your application and the chain. Providers typically connect to an RPC (Remote Procedure Call) endpoint, which allows your app to retrieve data like blocks and events. However, simply connecting to the chain doesn't enable full interaction.

To interact with the chain — whether by querying storage, making transactions, or calling runtime methods — you also need to understand what data is available and how to format it. This is where metadata becomes crucial. The chain's metadata contains a detailed description of all the storage items, runtime functions, and transactions available on that network, as well as their data types.

Here's how the process works:

During runtime, PAPI can automatically request the metadata from the chain you're connected to. From this metadata, it generates codecs (serialization and deserialization tools) to communicate with the chain's functions and storage. Before development, however, you need to have this information ready, in order to make your life easier on knowing how to communicate with the chain.

PAPI simplifies this with its CLI (Command Line Interface), which allows you to download the chain's metadata ahead of time. This metadata is then used to generate all the necessary type descriptors, so you don't have to manually figure out the structure of every interaction.

In practice, using the CLI to download metadata ensures that your app stays in sync with the specific network you're developing for, especially if that chain undergoes runtime upgrades or type changes.

That CLI's syntax is:

```bash
$ npx papi add --help

Usage: polkadot-api add [options] <key>

Add a new chain spec to the list

Arguments:
  key                         Key identifier for the chain spec

Options:
  --config <filename>         Source for the config file
  -f, --file <filename>       Source from metadata encoded file
  -w, --wsUrl <URL>           Source from websocket URL
  -c, --chainSpec <filename>  Source from chain spec file
  -n, --name <name>           Source from a well-known chain (choices: "ksmcc3", "paseo",
                              "polkadot", "polkadot_collectives", "rococo_v2_2", "westend2", [...])
  --wasm <filename>           Source from runtime wasm file
  --no-persist                Do not persist the metadata as a file
  --skip-codegen              Skip running codegen after adding
  -h, --help                  display help for command
```

The `papi add` command is used to register a new chain in your Polkadot project. When running this command, you need to provide a key — a unique identifier that will be used as a constant name when generating code for the chain. Additionally, you specify a source for the chain's metadata using one of the following flags:

`-f`, `-w`, `-c`, `-n`, or `--wasm`, depending on whether the metadata comes from a file, websocket, chain, or other source.

The command then downloads the latest metadata for the chain and stores it in a `.papi` folder. This folder contains:

- A configuration file called `polkadot-api.json`, which holds the setup information for the chain.
- A metadata file named `${key}.scale`, which contains the chain's specific metadata for later use.

This structure ensures that all the necessary metadata for interacting with the chain is preloaded and organized, streamlining your development process.

### Adding Polkadot chain

Now that the CLI is understood, let's get going with this and run:

```bash
$ bunx papi add dot -n polkadot
```

**Note**: `bunx` is the equivalent package runner for bun (as `npx` is for npm). You can read more here.

What happened here? Using `bunx` we asked (politely) from Polkadot API to fetch for you, in a `dot` "variable", the metadata from (the well-known-chain) `polkadot`.

The outcome of the command should be the following:

```bash
$ bunx papi add dot -n polkadot

✔ Metadata saved as .papi/metadata/dot.scale
Saved new spec "dot"
Reading metadata
CLI Building entry: .papi/descriptors/src/index.ts
CLI Using tsconfig: tsconfig.json
CLI tsup v8.3.0
CLI Target: esnext
CJS Build start
ESM Build start
ESM .papi/descriptors/dist/index.mjs                  9.88 KB
ESM .papi/descriptors/dist/metadataTypes-FYTIEX4M.mjs 146.06 KB
ESM .papi/descriptors/dist/descriptors-BGFWDDEF.mjs   25.73 KB
ESM ⚡️ Build success in 20ms
CJS .papi/descriptors/dist/index.js 190.36 KB
CJS ⚡️ Build success in 20ms
Compilation started
Compilation successful
bun install
bun install v1.1.7 (b0b7db5c)

 + @polkadot-api/descriptors@.papi/descriptors

 1 package installed [19.00ms]
```

So what PAPI did for you, behind the scenes?

1. Created a directory called `.papi` and under it in the dir `metadata` saved all the latest metadata for polkadot;
2. In your `package.json` file added a dependency link to the descriptors that are created: `"@polkadot-api/descriptors": "file:.papi/descriptors"`.
3. Under the `.papi` directory, created a PAPI configuration file called `polkadot-api.json` that looks like this:

```json
{
 "version": 0,
 "descriptorPath": ".papi/descriptors",
 "entries": {
   "dot": {
     "chain": "polkadot",
     "metadata": ".papi/metadata/dot.scale"
   }
 }
}
```

and contains in entries the "variable" `dot`, linked to the respective chain and metadata;

**Note**: the command `bunx papi add dot -n polkadot` is "same" if we used an RPC endpoint with the flag `-w`. "Same" should not be lightly taken into account. This is not entirely correct. If the PAPI's entries are used instead of an RPC endpoint, then the metadata are downloaded in a more decentralized manner - instead of being downloaded from 1 specific url.

```bash
$ bunx papi add -w wss://polkadot-collectives-rpc.polkadot.io dot
```

but since polkadot is a known chain, the first command will suffice

In just few words - configured all the paths and needed dependencies with just 1 command.

### Adding people and collectives parachains

Let's run the commands for the rest of the chains we need:

```bash
$ bunx papi add people -n polkadot_people
```

and

```bash
$ bunx papi add collectives -n polkadot_collectives
```

### Configuration Complete

Configuration is now finished! All the necessary chains are set up in your project, and the metadata is neatly organized in a structured directory.

**Note**: It's a great idea to add PAPI to the "postinstall" script in your `package.json` to automate the generation of types after installation. (see package.json file for how that looks.)

## Connection Process

The connection process for PAPI follows a structured workflow that ensures your application can both connect to and interact with the Polkadot network. Here's a step-by-step explanation:

### 1. Provider Setup

The first step in connecting to a chain is creating a provider, which acts as a communication bridge between your application and the blockchain. PAPI offers multiple ways to establish this connection, such as using:

- **getWsProvider (the WebSocket Provider)**: Connects via a WebSocket URL, often used for real-time interactions.
- **Smoldot Provider**: A lightweight option that runs a light client in the browser, particularly useful for environments with limited resources.

In your app, you would initialize the provider like this:

```typescript
import { getWsProvider } from "polkadot-api/ws-provider/web";
...
const provider = new getWsProvider('wss://rpc.polkadot.io');
```

### 2. Client Initialization

After setting up the provider, the next step is to initialize a client.

The client is responsible for making RPC calls to the chain, fetching metadata, and enabling interactions like querying storage or sending transactions.

```typescript
import { createClient, type PolkadotClient } from "polkadot-api";
...
const client: PolkadotClient = createClient(provider);
```

The `PolkadotClient` interface shapes the top-level API for polkadot-api. Once we get a client using `createClient` function, the following can be used:

```typescript
interface PolkadotClient {
  /**
   * Retrieve the ChainSpecData as it comes from the [JSON-RPC
   * spec](https://paritytech.github.io/json-rpc-interface-spec/api/chainSpec.html)
   */
  getChainSpecData: () => Promise<ChainSpecData>;

  /**
   * Observable that emits `BlockInfo` from the latest known finalized block.
   * It's a multicast and stateful observable, that will synchronously replay
   * its latest known state.
   */
  finalizedBlock$: Observable<BlockInfo>;
  /**
   * @returns Latest known finalized block.
   */
  getFinalizedBlock: () => Promise<BlockInfo>;

  /**
   * Observable that emits an Array of `BlockInfo`, being the first element the
   * latest known best block, and the last element the latest known finalized
   * block. It's a multicast and stateful observable, that will synchronously
   * replay its latest known state. This array is an immutable data structure;
   * i.e. a new array is emitted at every event but the reference to its
   * children are stable if the children didn't change.
   *
   * Note that subscribing to this observable already supersedes the need of
   * subscribing to `finalizedBlock$`, since the last element of the array will
   * be the latest known finalized block.
   */
  bestBlocks$: Observable<BlockInfo[]>;
  /**
   * @returns Array of `BlockInfo`, being the first element the latest
   *          known best block, and the last element the latest known
   *          finalized block.
   */
  getBestBlocks: () => Promise<BlockInfo[]>;

  /**
   * Observable to watch Block Body.
   *
   * @param hash  It can be a block hash, `"finalized"`, or `"best"`
   * @returns Observable to watch a block body. There'll be just one event
   *          with the payload and the observable will complete.
   */
  watchBlockBody: (hash: string) => Observable<HexString[]>;
  /**
   * Get Block Body (Promise-based)
   *
   * @param hash  It can be a block hash, `"finalized"`, or `"best"`
   * @returns Block body.
   */
  getBlockBody: (hash: string) => Promise<HexString[]>;

  /**
   * Get Block Header (Promise-based)
   *
   * @param hash  It can be a block hash, `"finalized"` (default), or
   *              `"best"`
   * @returns Block hash.
   */
  getBlockHeader: (hash?: string) => Promise<BlockHeader>;

  /**
   * Broadcast a transaction (Promise-based)
   *
   * @param transaction  SCALE-encoded tx to broadcast.
   * @param at           It can be a block hash, `"finalized"`, or `"best"`.
   *                     That block will be used to verify the validity of
   *                     the tx, retrieve the next nonce,
   *                     and create the mortality taking that block into
   *                     account.
   */
  submit: (
    transaction: HexString,
    at?: HexString,
  ) => Promise<TxFinalizedPayload>;
  /**
   * Broadcast a transaction and returns an Observable. The observable will
   * complete as soon as the transaction is in a finalized block.
   *
   * @param transaction  SCALE-encoded tx to broadcast.
   * @param at           It can be a block hash, `"finalized"`, or `"best"`.
   *                     That block will be used to verify the validity of
   *                     the tx, retrieve the next nonce,
   *                     and create the mortality taking that block into
   *                     account.
   */
  submitAndWatch: (
    transaction: HexString,
    at?: HexString,
  ) => Observable<TxBroadcastEvent>;

  /**
   * Returns an instance of a `TypedApi`
   *
   * @param descriptors  Pass descriptors from `@polkadot-api/descriptors`
   *                     generated by `papi` CLI.
   */
  getTypedApi: <D extends ChainDefinition>(descriptors: D) => TypedApi<D>;

  /**
   * This will `unfollow` the provider, disconnect and error every subscription.
   * After calling it nothing can be done with the client.
   */
  destroy: () => void;

  /**
   * This API is meant as an "escape hatch" to allow access to debug endpoints
   * such as `system_version`, and other useful endpoints that are not spec
   * compliant.
   *
   * @example
   *
   *   const systemVersion = await client._request<string>("system_version", [])
   *   const myFancyThhing = await client._request<
   *     { value: string },
   *     [id: number]
   *   >("very_fancy", [1714])
   *
   */
  _request: <Reply = any, Params extends Array<any> = any[]>(
    method: string,
    params: Params,
  ) => Promise<Reply>;
}
```

**Note**: `PolkadotClient` heavily relies on rxjs' Observable, used as well under the hood of Promise-based methods. Every method is fairly straight-forward and already documented exhaustively, except for `getTypedApi`. Let's dive into it.

Information from: https://papi.how/client

## Remote Procedure Call (RPC) endpoints

In the Polkadot ecosystem, RPC endpoints are crucial for allowing external applications, wallets, dApps, and nodes to interact with the blockchain. These endpoints provide access to the chain's functionality and data, enabling developers to query the network, submit transactions, and more. Here's an overview of what RPC endpoints are and how they function in Polkadot.

An RPC endpoint is a URL or connection point that an application or client uses to communicate with a blockchain node. In Polkadot, RPC endpoints are generally provided by public nodes, allowing developers to interact with the blockchain without running their own full node. These endpoints offer access to the chain's information such as:

- Blockchain state (e.g., balances, storage)
- Runtime calls (e.g., transaction submission, governance voting)
- Block and transaction data (e.g., querying block heights, block hashes)
- Network data (e.g., peer information, sync status) etc...

In a previous step, we covered how to set up a provider and initialize the client, giving us a connection to the Polkadot network. We also introduced the `PolkadotClient` interface, which serves as the high-level API for interacting with the network through polkadot-api.

Now, we'll focus on two key methods from this interface that we'll use in the upcoming steps:

- **getChainSpecData**: This method retrieves the chain specification data, providing essential information about the network's configuration. **IMPORTANT NOTE**: This method is used in this tutorial, but it should not be used in production apps. Reason is that chain information is not standardized on-chain yet (RFC-8 should be implemented for this to happen). So as a heads up you may use this here but do NOT use in real dApps.
- **getFinalizedBlock**: This allows us to fetch the latest finalized block, which is useful for ensuring we're working with the most stable and confirmed state of the blockchain.

Try to log the `polkadotClient` for this step in order to see these methods as output.

## Create and Implement the `printChainInfo` Function

Next, we'll create an async function named `printChainInfo`, which will fetch and display important chain information like the chain's name and its latest finalized block.

Here's what we'll do:

1. **Create the function**: Define an async function named `printChainInfo` that accepts a client parameter of type `PolkadotClient`.
2. **Fetch the chain specifications**: Inside the function, use the `client.getChainSpecData()` method to retrieve the chain's specification. Don't forget to await the result and store it in a constant named `chainSpec`. **IMPORTANT NOTE**: This method is used in this tutorial, but it should not be used in production apps.
3. **Fetch the latest finalized block**: Next, call the `client.getFinalizedBlock()` method to get the most recently finalized block. Again, await the result and store it in a constant called `finalizedBlock`.
4. **Print the data**: Finally, log the chain's name (`chainSpec.name`) and the finalized block number (`finalizedBlock.number`) in a user-friendly message.

In the next steps, we'll dive deeper into how to call this function and work with the fetched data. Let's keep moving!

## Some specifics around PAPI are needed

As explained in a previous step, running the CLI command `papi add`, downloads the metadata for a chain and then uses that metadata to generate all the type descriptors, placing them under the `.papi` directory.

It's important to know that the descriptors exported by the codegen should be treated as a black box. When importing the descriptors of a chain, the type might not actually match what's in runtime, and its internals are subject to change. It has to be treated as an opaque token, passing it directly to client's method: `.getTypedApi()`. That method returns a `TypedApi` interface.

### TypedAPI interface

The `TypedApi` interface, simplifies interaction with the runtime metadata, making it easy to query storage, submit transactions, and more — all while offering a smooth developer experience.

It achieves this by utilizing the type descriptors generated by the PAPI CLI (discussed earlier), which are used to define the types available during development.

This structure allows for seamless access to chain functionality, ensuring that everything from runtime calls to storage queries is fully typed, reducing errors and making your code more reliable.

The structure of the `TypedApi` object looks like this:

```typescript
type TypedApi = {
  query: StorageApi;
  tx: TxApi;
  event: EvApi;
  apis: RuntimeCallsApi;
  constants: ConstApi;
  compatibilityToken: Promise<CompatibilityToken>;
};
```

### Example of using

In order to "access the chain functionality" as described the following code snippet can be used:

```typescript
// Import the generated descriptor
import { dot } from "@polkadot-api/descriptors";
....
// after creating the provider and initializing the client
// use that client to get the interface by passing the descriptor
const dotApi = client.getTypedApi(dot);
...
// Then the strongly typed interface can be used in a sync or async
// manner depending on what needs to be called from the interface
// (deep dive into more here: https://papi.how/typed/ )
const accountInfo = await dotApi.query.System.Account.getValue(address);
```