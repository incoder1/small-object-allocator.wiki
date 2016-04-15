# Small Object Allocator
## Motivation
This library is multi thread/multi CPU(multi CPU) optimized version taken from Locki Small Object described by Andrei Alexandrescu in Modern C++ Design: Generic Programming and Design Patterns Applied  book.

Original algorithm of thread synchronization described by Andrei is no longer valid for the now days hardware. Since thread synchronization approach used by Andrei brings to the memory allocation bottleneck in now days applications optimized for multi-core CPUs, so that default libc memory allocator from C++ run-time works faster in most cases.

Small Object Allocator uses same to Locki Small Object low level algorithm on the lowest chunk level, but another ways to thread synchronizations, searching for chunking etc.     

Library is based on Boost C++ libraries including Boost Atomic, Boost Config, Boost Move (portable move semantic), Boost System and Boost Thread.

Library is also designed in order to use small objects controlled by boost::intrusive_ptr instead of unique or shared smart pointers, for the better reference counting performance and reducing the total number of cache misses.

Unlike general propose memory allocators like PDMalloc or JEMalloc Small Object Allocator used only for 'small' objects, i.e. object with size less then 128 bit for 64 bit or less then 64 bit for 32 bit addressing applications.
This means Small Object Allocator do not override global new and delete operators.

Small Object allocator can be used with C++ 03 compatible compiler, this is run-time library can be static or dynamic linked.

## Usage
Typical use case of using library

#include <object.hpp>

class Widget:public virtual smallobject::object {
public:
  explicit Widget():
    smallobject::object()
  {}
  virtual ~Widget() BOOST_NOEXCEPT_OR_NOTHROW {
    std::cout<<"Widget destroyed"<<std::endl;
  }
};

DECLARE_SPTR_TYPE(Widget);

int main(int argc, const char **argv) {
   s_Widget wdg( new Widget() );
}

## Tested compilers and Platforms
Microsoft Windows (Vista is minimal supported version)
GCC-TDM (MinGW 32/64) v 5.1 
LLVM CLang 
Linux Kernel v3
GCC 5.5
CLang 