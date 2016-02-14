Nittro includes a NEON parser / encoder class Nittro.Neon.Neon with the following methods:

#### Neon.encode(data[, options])
Encodes 'data' as a NEON string. 'options' is a bitmask which may currently be set only to the Neon.BLOCK constant to signify the output should be formatted as a block instead the default inline output.

#### Neon.decode(input)
Decodes 'input' and returns an [[Utils.HashMap|Utils#hashmap]] instance containing the parsed data.
