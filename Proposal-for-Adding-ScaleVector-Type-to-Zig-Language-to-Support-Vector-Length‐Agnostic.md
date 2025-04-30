## **Background**

With recent advancements in hardware, vector length-agnostic architectures (e.g., ARM SVE/SVE2, RISC-V Vector Extension) have gained widespread adoption. These platforms allow programs to leverage varying vector lengths without recompilation, enabling automatic performance improvements on newer hardware with longer vectors. However, Zig currently lacks support for this feature. Existing SIMD vectors in Zig (fixed at 128 bits) underutilize hardware capabilities (e.g., 1024-bits vectors), requiring manual recompilation for optimization. Workarounds like assembly or CPU-specific intrinsics are error-prone and lack type safety. Zig’s Vector type excels for fixed-length SIMD but cannot adapt dynamically.

this proposal suggests adding a new ScaleVector type in the Zig language to represent length-agnostic vectors, this will enabling Zig to generate code that automatically adapts to hardware-supported vector length-agnostic.

### **Syntax of the ScaleVector Type**
```
@ScaleVector(comptime base_len: comptime_int, Element: type) type
```
* base_len: Number of elements in base vector
* Element: Type of vector elements (e.g., u32, f64).
ScaleVector is obtained by scaling the base vector. If two ScaleVectors are used together, base_len will also be multiplied by 2.

### **Supported Operations and Functions**
All operators and functions that currently support the Vector type in the Zig language should also support the ScaleVector type.
* operators: +, -, *, /, <<, >>, ==, etc.
* Builtin functions: @select, @mulAdd, @sqrt, @splat, @reduce, @byteSwap, etc.

### **Internal Representation**
The ScaleVector type is represented in Zig's builtin as:
```
pub const ScaleVector = struct {
    base_len: comptime_int,
    child: type,
};
```

### **Key Differences and Limitations**
A significant difference between the ScaleVector type and other types is that its size is not determined at compile time. This means the @sizeOf function cannot be used to retrieve the size of ScaleVector. As a result:

* The ScaleVector type cannot be used as a field member in struct or union types.
* It cannot be converted to other types using @bitCast.
Values of the ScaleVector type can only be used independently. You can use load and store operations to read ScaleVector values from slices and save them to slices, similar to how the Vector type is handled. Here’s an example of its usage:
```
const array: [1024]u32 = @splat(42);
var vec: @ScaleVector(8, u32) = array[0..vecLength(8, u32)];
vec += @as(@ScaleVector(8, u32), @splat(37));
array[0..vecLength(8, u32)] = vec;
```

### **Runtime Vector Length**
All ScaleVector types on the same CPU have the same vector length, and this value is a constant that does not change during runtime. A builtin runtime constant value @vecBits can be added to the Zig language to represent this value. The value of @vecBits can be obtained by generating corresponding code in the Zig compiler to retrieve it from hardware registers.

The ScaleVector type also has a scale value, which is calculated by dividing @vecBits by 128. This is because hardware-supported ScaleVector vector lengths are always multiples of 128 bits. For example, if the vector length @vecBits on a CPU is 256 bits (twice 128 bits), the scale value would be 2.

### **Understanding base_len**
The base_len in the ScaleVector type indicates whether one vector register or two vector registers are used, as vector registers can be concatenated. It is calculated as @vecBits divided by the size of the element type in the ScaleVector. For instance:

* If @vecBits is 256 bits and the element type is u32 (32 bits), using one vector register results in a base_len of 8 (256 / 32 = 8).
* Using two vector registers would result in a base_len of 16.
* The value of base_len must be a power of two.

### **Standard Library Support**
For ease of use, the standard library provides a function called vecLength to calculate the number of elements of the ScaleVector type, which is implemented as follows:
```
pub fn vecLength(comptime base_len: comptime_int, comptime T: type) u16 {
    return base_len * @divExact(@vecBits, 128);
}
```
### **Conclusion**
With this new ScaleVector type, the Zig language effectively supports the hardware feature of vector length-agnostic. It can generate code that automatically adapts to CPUs supporting different vector lengths, fully utilizing the performance of high-performance CPUs with longer vector lengths.