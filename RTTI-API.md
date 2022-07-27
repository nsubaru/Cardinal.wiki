Runtime type information API is responsible for types information in time of program execution. Its most common usage is types storing and serialization.

Each type, used in RTTI have own type record in executable file section **.TYPE** this records doesn't have any ordering but you can iterate on all types via RTTI API.
All types have general type information:
- SizeT OffsetToCttiMetaDatac -> relative offset to type class specific data
- UniversalTypeIdentificator TypeId -> rtti identifier of implemented type as uuid where first part is kernel version and second is internal type id(from implementation it is pointer to function which return cxx type_info object)
- CTTI::EType TypeClass - ctti type class represent type category, each type category has own specific fields
- MetaDataForDynamicRecord MetaDataForDynamic - struct of function addresses for Dynamic type support and serialization/deserialization
- TypeModificator TypeModificators - CV-classificators + serializability
- TextMetaData Name - processed type name
- TextMetaData CxxName - C++ type name without any processing
- TextMetaData SerializationSchema - ctti serialization schema

Some(many) type categories have subtypes(fields, properties, etc.). 
for defining rtti collection we use next structure:
- SizeT OffsetToFirstItem -> offset to first item of this collection. **Must be immediately after this struct**
- SizeT Count -> item count of this collection
- SizeT SizeOfCollection -> size of this collection, **including this struct**

All collection types have inner type which is item type and they recorded as fields
Enumerations hold their values as fields of rtti records

Also many types have fields. For this case we use item record with next structure:
- UniversalTypeIdentificator TypeId -> type id for field(second part is null for enumerations)
- CTTI::EType TypeClass -> type category of field
- MetaDataForDynamicRecord MetaDataForDynamic -> helper function for Dynamic supporting
- TypeModificator TypeModificators - CV-classificators
- TextMetaData FieldName - field name for collection: Item, Key, Value, etc.
- TextMetaData TypeName - processed type name of field 

Note: __enumerations have their specific rules__

Each type class have its own record structure:
- Logic types:
  - General type information
- Numeric types:
  - General type information
  - Boolean -> IsSigned
- Float point numeric types:
  - General type information
- Character types:
  - General type information
- Enumeration types:
  - General type information
  - Collection -> RttiCollection - header for fields, where counted equal enumeration values count and enumeration underlying type
  - UnderlyingType -> Item: enumeration underlying type ([U]Int8, [U]Int16, [U]Int32, [U]Int64) 
  - Item -> Items[]: enumeration values where **FieldName** is a numeric value of enumeration, **TypeName** is a name of enumeration values, all items have **TypeModificators** const + serializable

- Collection types:
  - General type information
  - Boolean -> IsConcurencySupport
  - Boolean -> IsIndexable
  - Item -> Item

- String types:
  - General type information
  - Item -> CharacterType

- Fixed collection types:
  - General type information
  - Boolean -> IsConcurencySupport
  - SizeT -> CollectionItemsCount
  - Collection -> RttiCollection - header for fields
  - Item -> Item

- Associable collection types:
  - General type information
  - Boolean -> IsConcurencySupport
  - Collection -> RttiCollection - header for fields
  - Item -> Item
  - Item -> Key
  - Value -> Value

- Box types:
  - General type information
  - Item -> Item

- Tuple types:
  - General type information
  - Collection -> RttiCollection - header for fields
  - Item -> Items[]

- Pair types:
  - General type information
  - Collection -> RttiCollection - header for fields
  - Item -> Key
  - Value -> Value

- Pointer types:
  - General type information
  - Collection -> RttiCollection - header for fields
  - Item -> Type

- Reference types:
  - General type information
  - Boolean -> IsLvalue
  - Collection -> RttiCollection - header for fields
  - Item -> Type

- Fixed array types:
  - General type information
  - SizeT -> Count
  - Collection -> RttiCollection - header for fields
  - Item -> Item

- Structures types:
  - General type information
  - TBaseGetter -> BaseGetter - address of function which will get inner struct of type(only if it need)
  - Collection -> RttiCollection - header for fields
  - Item -> Fields[]

- Dynamic object types:
  - General type information

- Pod types:
  - General type information

Classes and interfaces with ctti definitions have its own specific structure:
- SizeT ConstructorsOffset;
- SizeT InterfacesOffset;
- SizeT PropertiesOffset;
- SizeT MethodsOffset;
- ConstructorsCollection Constructors;
- InterfacesCollection Interfaces;
- PropertiesCollection Properties;
- MethodsCollection Methods;