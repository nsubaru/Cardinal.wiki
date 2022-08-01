Metadata in this case is a type description which will be transferred, this description is textual and quite simple to analyze.
The description of any type consists of next components:
1. Formatted name, for example ```Cardinal::Boolean ```;
2. Number from zero of class type, for example 0 for **Logic** type;
3. The type size inside memory, without data, indicated by pointers\references is ```sizeof(T) ``` where T is a type. 
For example: ```Cardinal::Boolean```;
4. Static size, equal to size of the type or 0, if the type has a dynamic size. In this case, serialized data stores size before the data as a value of **SizeT** type;
5. Additional static data hint. For custom structures it is a fields description. For tuple - number of elements, For string - code page of characters;
6. Nested types, if any of them exists.
The separator is a symbol  **```|```**.
Nested types are screened in curly braces. The root type is also in curly braces. 

Metadata example of composite complex type:
```
{
    Cardinal::Containers::Tuple<Cardinal::Containers::Dictionary<Cardinal::Containers::List<Cardinal::Containers::FixedArray<10, Cardinal::Int16>>>, Cardinal::Containers::PriorityQueue<Cardinal::Int16, Cardinal::String>, Cardinal::Boolean>|
    10|
    88|
    0|
    3|
    {
        Cardinal::Containers::Dictionary<Cardinal::Containers::List<Cardinal::Containers::FixedArray<10, Cardinal::Int16>>>|
        9|
        40|
        0|
        |
        {
            Cardinal::Containers::Pair<Cardinal::String, Cardinal::Containers::List<Cardinal::Containers::FixedArray<10, Cardinal::Int16>>>|
            11|
            88|
            0|
            |
            {
                Cardinal::String|
                7|
                40|
                0|
                UTF-16LE|
                {
                    Cardinal::UChar|
                    4|
                    2|
                    2|
                    |
                }
            }
            {
                Cardinal::Containers::List<Cardinal::Containers::FixedArray<10, Cardinal::Int16>>|
                6|
                40|
                0|
                |
                {
                    Cardinal::Containers::FixedArray<10, Cardinal::Int16>|
                    8|
                    40|
                    0|
                    1|
                    {
                        Cardinal::Int16|
                        1|
                        4|
                        4|
                        |
                    }
                }
            }
        }
    }
    {
        Cardinal::Containers::PriorityQueue<Cardinal::Int16, Cardinal::String>|
        9|
        40|
        0|
        |
        {
            Cardinal::Containers::Pair<Cardinal::Int16, Cardinal::String>|
            11|
            48|
            0|
            |
            {
                Cardinal::Int16|
                1|
                4|
                4|
                |
            }
            {
                Cardinal::String|
                7|
                40|
                0|
                UTF-16LE|
                {
                    Cardinal::UChar|
                    4|
                    2|
                    2|
                    |
                }
            }
        }
    }
    {
        Cardinal::Boolean|
        0|
        1|
        1|
        |
    }
}
```