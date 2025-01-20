This file contains a pretty-printed representation of ledger type declarations, which are built into the compiler at a "deep" level and cannot be observed in a PureScript source file (and likely will not work with the documentation generator). 

Every declaration here is imported with `Prim`, i.e., implicitly (both qualified an unqualified) into every module compiled by Purus. 

The declarations: 

```purescript
Address :: ({ credential :: Prim.Credential, stakingCredential :: (Prim.Maybe (Prim.StakingCredential)) } -> (Prim.Address))

AssocMap :: forall (k :: Prim.Type) (v :: Prim.Type). (List (((Prim.Tuple2 ((k :: Prim.Type))) ((v :: Prim.Type)))) -> (((Prim.AssocMap ((k :: Prim.Type))) ((v :: Prim.Type)))))

Certifying :: (Prim.DCert -> (Prim.ScriptPurpose))

CurrencySymbol :: (Builtin.BuiltinByteString -> (Prim.CurrencySymbol))

DCertDelegDeRegKey :: (Prim.StakingCredential -> (Prim.DCert))

DCertDelegDelegate :: (Prim.StakingCredential -> ((Prim.PubKeyHash -> (Prim.DCert))))

DCertDelegRegKey :: (Prim.StakingCredential -> (Prim.DCert))

DCertGenesis :: Prim.DCert

DCertMir :: Prim.DCert

DCertPoolRegister :: (Prim.PubKeyHash -> ((Prim.PubKeyHash -> (Prim.DCert))))

DCertPoolRetire :: (Prim.PubKeyHash -> ((Prim.Int -> (Prim.DCert))))

Datum :: (Builtin.BuiltinData -> (Prim.Datum))

DatumHash :: (Builtin.BuiltinByteString -> (Prim.DatumHash))

Finite :: forall (a :: Prim.Type). ((a :: Prim.Type) -> ((Prim.Extended ((a :: Prim.Type)))))

Interval :: forall (a :: Prim.Type). ({ from :: (Prim.LowerBound ((a :: Prim.Type))), to :: (Prim.UpperBound ((a :: Prim.Type))) } -> ((Prim.Interval ((a :: Prim.Type)))))

Just :: forall (a :: Prim.Type). ((a :: Prim.Type) -> ((Prim.Maybe ((a :: Prim.Type)))))

LedgerBytes :: (Builtin.BuiltinByteString -> (Prim.LedgerBytes))

Lovelace :: (Prim.Int -> (Prim.Lovelace))

LowerBound :: forall (a :: Prim.Type). ((Prim.Extended ((a :: Prim.Type))) -> ((Prim.LowerBound ((a :: Prim.Type)))))

Minting :: (Prim.CurrencySymbol -> (Prim.ScriptPurpose))

NegInf :: forall (a :: Prim.Type). (Prim.Extended ((a :: Prim.Type)))

NoOutputDatum :: Prim.OutputDatum

Nothing :: forall (a :: Prim.Type). (Prim.Maybe ((a :: Prim.Type)))

OutputDatum :: (Prim.Datum -> (Prim.OutputDatum))

OutputDatumHash :: (Prim.DatumHash -> (Prim.OutputDatum))

POSIXTime :: (Prim.Int -> (Prim.POSIXTime))

PosInf :: forall (a :: Prim.Type). (Prim.Extended ((a :: Prim.Type)))

PubKeyCredential :: (Prim.PubKeyHash -> (Prim.Credential))

PubKeyHash :: (Builtin.BuiltinByteString -> (Prim.PubKeyHash))

Redeemer :: (Builtin.BuiltinData -> (Prim.Redeemer))

RedeemerHash :: (Builtin.BuiltinByteString -> (Prim.RedeemerHash))

Rewarding :: (Prim.StakingCredential -> (Prim.ScriptPurpose))

ScriptContext :: ({ txInfo :: Prim.TxInfo, purpose :: Prim.ScriptPurpose } -> (Prim.ScriptContext))

ScriptCredential :: (Prim.ScriptHash -> (Prim.Credential))

ScriptHash :: (Builtin.BuiltinByteString -> (Prim.ScriptHash))

Spending :: (Prim.TxOutRef -> (Prim.ScriptPurpose))

StakingHash :: (Prim.Credential -> (Prim.StakingCredential))

StakingPtr :: (Prim.Int -> ((Prim.Int -> ((Prim.Int -> (Prim.StakingCredential))))))

TokenName :: (Builtin.BuiltinByteString -> (Prim.TokenName))

TxId :: (Builtin.BuiltinByteString -> (Prim.TxId))

TxInInfo :: ({ txOutRef :: Prim.TxOutRef, resolved :: Prim.TxOut } -> (Prim.TxInInfo))

TxInfo :: ({ inputs :: List (Prim.TxInInfo), referenceInputs :: List (Prim.TxInInfo), outputs :: List (Prim.TxOut), fee :: Prim.Value, mint :: Prim.Value, dCert :: List (Prim.DCert), wdrl :: ((Prim.AssocMap (Prim.StakingCredential)) (Prim.Int)), validRange :: (Prim.Interval (Prim.POSIXTime)), signatories :: List (Prim.PubKeyHash), redeemers :: ((Prim.AssocMap (Prim.ScriptPurpose)) (Prim.Redeemer)), data :: ((Prim.AssocMap (Prim.DatumHash)) (Prim.Datum)), id :: Prim.TxId } -> (Prim.TxInfo))

TxOut :: ({ address :: Prim.Address, value :: Prim.Value, datum :: Prim.OutputDatum, referenceScript :: (Prim.Maybe (Prim.ScriptHash)) } -> (Prim.TxOut))

TxOutRef :: ({ id :: Prim.TxId, idx :: Prim.Int } -> (Prim.TxOutRef))

UpperBound :: forall (a :: Prim.Type). ((Prim.Extended ((a :: Prim.Type))) -> ((Prim.UpperBound ((a :: Prim.Type)))))

Value :: (((Prim.AssocMap (Prim.CurrencySymbol)) (((Prim.AssocMap (Prim.TokenName)) (Prim.Int)))) -> (Prim.Value))

ghci> import Language.Purus.Pretty
ghci> import Language.Purus.Prim.LedgerData 
ghci> prettyD
prettyDataDecl     prettyDatatypes    prettyDeclType     prettyDeclaration
ghci> prettyData
prettyDataDecl   prettyDatatypes
ghci> prettyDatatypes ledgerDatatypes 
newtype Address  = 
  Address ({ credential :: Prim.Credential, stakingCredential :: (Prim.Maybe (Prim.StakingCredential)) })

newtype AssocMap (k :: Prim.Type) (v :: Prim.Type) = 
  AssocMap (List (((Prim.Tuple2 ((k :: Prim.Type))) ((v :: Prim.Type)))))

data Credential  = 
  PubKeyCredential (Prim.PubKeyHash)
  | ScriptCredential (Prim.ScriptHash)

newtype CurrencySymbol  = 
  CurrencySymbol (Builtin.BuiltinByteString)

data DCert  = 
  DCertDelegRegKey (Prim.StakingCredential)
  | DCertDelegDeRegKey (Prim.StakingCredential)
  | DCertDelegDelegate (Prim.StakingCredential) (Prim.PubKeyHash)
  | DCertPoolRegister (Prim.PubKeyHash) (Prim.PubKeyHash)
  | DCertPoolRetire (Prim.PubKeyHash) (Prim.Int)
  | DCertGenesis 
  | DCertMir 

newtype Datum  = 
  Datum (Builtin.BuiltinData)

newtype DatumHash  = 
  DatumHash (Builtin.BuiltinByteString)

data Extended (a :: Prim.Type) = 
  NegInf 
  | Finite ((a :: Prim.Type))
  | PosInf 

newtype Interval (a :: Prim.Type) = 
  Interval ({ from :: (Prim.LowerBound ((a :: Prim.Type))), to :: (Prim.UpperBound ((a :: Prim.Type))) })

newtype LedgerBytes  = 
  LedgerBytes (Builtin.BuiltinByteString)

newtype Lovelace  = 
  Lovelace (Prim.Int)

newtype LowerBound (a :: Prim.Type) = 
  LowerBound ((Prim.Extended ((a :: Prim.Type))))

data Maybe (a :: Prim.Type) = 
  Nothing 
  | Just ((a :: Prim.Type))

data OutputDatum  = 
  NoOutputDatum 
  | OutputDatumHash (Prim.DatumHash)
  | OutputDatum (Prim.Datum)

newtype POSIXTime  = 
  POSIXTime (Prim.Int)

newtype PubKeyHash  = 
  PubKeyHash (Builtin.BuiltinByteString)

newtype Redeemer  = 
  Redeemer (Builtin.BuiltinData)

newtype RedeemerHash  = 
  RedeemerHash (Builtin.BuiltinByteString)

newtype ScriptContext  = 
  ScriptContext ({ txInfo :: Prim.TxInfo, purpose :: Prim.ScriptPurpose })

newtype ScriptHash  = 
  ScriptHash (Builtin.BuiltinByteString)

data ScriptPurpose  = 
  Minting (Prim.CurrencySymbol)
  | Spending (Prim.TxOutRef)
  | Rewarding (Prim.StakingCredential)
  | Certifying (Prim.DCert)

data StakingCredential  = 
  StakingHash (Prim.Credential)
  | StakingPtr (Prim.Int) (Prim.Int) (Prim.Int)

newtype TokenName  = 
  TokenName (Builtin.BuiltinByteString)

newtype TxId  = 
  TxId (Builtin.BuiltinByteString)

newtype TxInInfo  = 
  TxInInfo ({ txOutRef :: Prim.TxOutRef, resolved :: Prim.TxOut })

newtype TxInfo  = 
  TxInfo ({ inputs :: List (Prim.TxInInfo), referenceInputs :: List (Prim.TxInInfo), outputs :: List (Prim.TxOut), fee :: Prim.Value, mint :: Prim.Value, dCert :: List (Prim.DCert), wdrl :: ((Prim.AssocMap (Prim.StakingCredential)) (Prim.Int)), validRange :: (Prim.Interval (Prim.POSIXTime)), signatories :: List (Prim.PubKeyHash), redeemers :: ((Prim.AssocMap (Prim.ScriptPurpose)) (Prim.Redeemer)), data :: ((Prim.AssocMap (Prim.DatumHash)) (Prim.Datum)), id :: Prim.TxId })

newtype TxOut  = 
  TxOut ({ address :: Prim.Address, value :: Prim.Value, datum :: Prim.OutputDatum, referenceScript :: (Prim.Maybe (Prim.ScriptHash)) })

newtype TxOutRef  = 
  TxOutRef ({ id :: Prim.TxId, idx :: Prim.Int })

newtype UpperBound (a :: Prim.Type) = 
  UpperBound ((Prim.Extended ((a :: Prim.Type))))

newtype Value  = 
  Value (((Prim.AssocMap (Prim.CurrencySymbol)) (((Prim.AssocMap (Prim.TokenName)) (Prim.Int)))))
```