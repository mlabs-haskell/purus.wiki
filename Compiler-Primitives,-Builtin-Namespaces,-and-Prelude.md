## Preamble 

Purus provides out-of-the-box support for Plutus `Builtin`s, PlutusData serialization/deserialization functions, and some other miscellaneous utility functions. 

## The `Builtin` Namespace 

Purus supports all Plutus `DefaultUni` builtins, with types and function names that should be intuitive to those familiar with the Haskell implementation, in a `Builtin` namespace. 

_The `Builtin` module is always implicitly imported_. That means that you never need to add 

```purescript 
import Builtin
```

If you wish to use the modules. For example, this is a valid Purus module: 

```purescript
module Main where 

main :: Int 
main = Builtin.addInteger 1 2
```

Purus supports the following types under the `Builtin` namespace: 
  - `BuiltinData`
  - `BuiltinPair` 
  - `BuiltinList` 
  - `BuiltinByteString 
  - `BuiltinElementG1` 
  - `BuiltinElementG2` 
  - `BuiltinM1Result` 

And it supports the full suite of `Builtin` functions, given here with their Purus types: 

  - `addInteger :: Int -> Int -> Int` 
  - `subtractInteger :: Int -> Int -> Int` 
  - `multiplyInteger :: Int -> Int -> Int` 
  - `divideInteger :: Int -> Int -> Int` 
  - `quotientInteger :: Int -> Int -> Int` 
  - `remainderInteger :: Int -> Int -> Int`
  - `modInteger :: Int -> Int -> Int`  
  - `equalsInteger :: Int -> Int -> Boolean` 
  - `lessThanInteger :: Int -> Int -> Boolean` 
  - `lessThanEqualsInteger :: Int -> Int -> Boolean` 
  - `appendByteString :: BuiltinByteString -> BuiltinByteString -> BuiltinByteString` 
  - `consByteString :: Int -> BuiltinByteString -> BuiltinByteString` 
  - `sliceByteString :: Int -> Int -> BuiltinByteString -> BuiltinByteString` 
  - `lengthOfByteString :: BuiltinByteString -> Int` 
  - `indexByteString :: BuiltinByteString -> Int -> Int` 
  - `equalsByteString :: BuiltinByteString -> BuiltinByteString -> Boolean` 
  - `lessThanByteString :: BuiltinByteString -> BuiltinByteString -> Boolean` 
  - `lessThanEqualsByteString :: BuiltinByteString -> BuiltinByteString -> Boolean` 
  - `sha2_256 :: BuiltinByteString -> BuiltinByteString` 
  - `sha3_256 :: BuiltinByteString -> BuiltinByteString` 
  - `blake2b_256 :: BuiltinByteString -> BuiltinByteString` 
  - `verifyEd25519Signature :: BuiltinByteString -> BuiltinByteString -> BuiltinByteString -> Boolean` 
  - `verifyEcdsaSecp256k1Signature :: BuiltinByteString -> BuiltinByteString -> BuiltinByteString -> Boolean` 
  - `verifySchnorrSecp256k1Signature :: BuiltinByteString -> BuiltinByteString -> BuiltinByteString -> Boolean` 
  - `appendString :: String -> String -> String` 
  - `equalsString :: String -> String -> Boolean` 
  - `encodeUtf8 :: String -> BuiltinByteString` 
  - `decodeUtf8 :: BuiltinByteString -> String` 
  - `ifThenElse :: forall (a :: Type). Boolean -> a -> a -> a` **SEE NOTE BELOW ON BOOLEANS AND IFTE**
  - `chooseUnit :: forall (a :: Type). Unit -> a -> a` 
  - `trace :: forall (a :: Type). String -> a -> a` 
  - `fstPair :: forall (a :: Type) (b :: Type). BuiltinPair a b -> a` 
  - `sndPair :: forall (a :: Type) (b :: Type). BuiltinPair a b -> b` 
  - `chooseList :: forall (a :: Type) (b :: Type). BuiltinList a -> b -> b` **SEE NOTE BELOW ON BUILTINLIST & LIST** 
  - `mkCons :: forall (a :: Type). a -> BuiltinList a -> BuiltinList a` 
  - `headList :: forall (a :: Type). BuiltinList a -> a` 
  - `tailList :: forall (a :: Type). BuiltinList a -> BuiltinList a` 
  - `nullList :: forall (a :: Type). BuiltinList a -> Boolean` 
  - `chooseData :: forall (a :: Type). BuiltinData -> a -> a -> a -> a -> a` 
  - `constrData :: Int -> BuiltinList BuiltinData -> BuiltinData` 
  - 
