Messaging implementation in Diana is broken into three parts:

- Marshalling
- Encoding
- Transport

As of 2023-09, all 3 parts are implemented from scratch and, roughly, are:

- Marshalling
  - Message structures are implemented 3 times: in C++ (unisim) with a slightly modified copy used for the Unreal Engine client, C# (2D client), and Python (object sim). Message structures construct themselves by decoding message payloads from the network.
- Encoding
  - Encoding uses bson, via the standard Python library, a custom implementation of a subset of the bson spec in C#, and a similar implementation (header-only) in C++.
- Transport
  - All transport is done over TCP, and Python and C++ both use an implementation of a multithreaded, multiplexed TCP socket server.

## Design Goals

The following design goals are written after the implementation, as of 2023-09, and are intended to guide the implementation of messaging components going forward.

Messages carry data and commands between components, and so any implementation of the messaging stack should be

- lightweight to create, send, and receive
- computationally and semantically atomic
  - A message should contain all information required to complete the operation communicated, and should be unambiguously actionable (or not actionable) regardless of the state of the receiver
  - A message should arrive intact and complete, or not at all

### Marshalling

#### Define once

Message marshalling and structure code should appear exactly once as the authoritative structure of messages, and code generation to generate the implementation code should use that as input.

This may be done through code generation, a single implementation exposed as an interface to other languages, etc...

#### Stability and versioning of interface

Message libraries should be somewhat backwards compatible, and versioning of the message definition source should be possible with semantic versioning, ensuring that compatibility can be maintained between clients.

### Encoding

#### Flexible to length, data types

Messages when encoded should be unconstrained by length, supporting messages that are megabytes or larger in size. Most messages will be small, but it is conceivable that entire art assets (textures, models, UI elements, etc...) may be shared via messages.

#### OPEN DISCUSSION: Support optional elements, large numbers of message types, or message transaction groups

Messages must be semantically atomic and complete, forcing all necessary context to be in a single message. However, a message need not always supply all elements. Consider the following examples:

A ship jettisons a piece of cargo, or a shuttle, in a direction with a velocity. The ship then needs to update it's mass, create a new object with a velocity and mass moving to represent the jettisoned item, and update the ship's velocity for conservation of momentum. To do this, we could have 3 message types:

  - UpdateMass
  - UpdateVelocity
  - Spawn

Since the two property messages are sent separately, there is no guarantee they will be applied at the same point in time (in the same tick). This may not be an issue in this example though.

This could also be done as two messages

  - UpdatePhysicalProperties
  - Spawn

UpdatePhysicalProperties would accept all possible physical properties to update, but not require any. This would allow for updating all necessary properties at the same time.

This could also be done by supporting large numbers of message types and transaction grouping, ensuring that processing of multiple messages happens in a single physics tick.

The simplest solution is to have optional properties in single messages, as that guarantees atomic handling for common flows.- The other two options require that the message marshalling implementation be able to handle new message added with little to no effort or work.

### Transport

#### Resistant to accidental corruption

#### Support parallelizing across clients

#### 

## Proposal

- Message structures defined in YAML.
- Message marshalling implemented in C++
- Message structures implemented in C++, code-generated from YAML by Python
- Message encoding implemented as both
  - bson encoding (for backwards compatibility)
  - binary encoding (for modern clients)