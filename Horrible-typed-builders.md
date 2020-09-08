```rust
#![allow(dead_code)]
#![allow(incomplete_features)]
#![feature(generic_associated_types)]
#![feature(const_generics)]

#[repr(C)]
struct Foo {
  a: u8,
  b: u8,
}

#[derive(Eq, PartialEq)]
enum Field {
  A,
  B,
}

trait X {
  type Builder<'a, P>;
}

impl X for Foo {
  type Builder<'a, P> = FooBuilder<'a, P, { Field::A }>;
}

struct FooBuilder<'a, P, const N: Field> {
  allocation: &'a mut [u8; 2],
  parent: P,
}

impl<'a, P> FooBuilder<'a, P, { Field::A }> {
  fn a(self, value: u8) -> FooBuilder<'a, P, { Field::B }> {
    self.allocation[0] = value;
    FooBuilder {
      allocation: self.allocation,
      parent: self.parent,
    }
  }
}

impl<'a, P> FooBuilder<'a, P, { Field::B }> {
  fn b(self, value: u8) -> P {
    self.allocation[1] = value;
    self.parent
  }
}

fn builder<'a>(allocation: &'a mut [u8; 2]) -> FooBuilder<'a, Done, { Field::A }> {
  FooBuilder {
    parent: Done,
    allocation,
  }
}

fn build_foo<'a, P>(builder: FooBuilder<'a, P, { Field::A }>) -> P {
  builder.a(1).b(2)
}

#[must_use]
struct Done;

impl Done {
  fn done(self) {}
}

fn main() {
  let buffer: &mut [u8; 2] = &mut [0, 0];

  let builder = builder(buffer);

  builder.a(10).b(20).done();

  assert_eq!(buffer[0], 10);
  assert_eq!(buffer[1], 20);

  let foo: &mut Foo = unsafe { std::mem::transmute(buffer) };

  assert_eq!(foo.a, 10);
  assert_eq!(foo.b, 20);
}

// struct FooBuilder<'buffer, Parent, const Next: u64 = 0> {
//   value: &'buffer mut Foo,
//   next: core::marker::PhantomData<Next>,
//   parent: core::marker::PhantomData<Parent>,
// }

// struct FooA;
// struct FooB;
// struct FooC;
// struct Done;

// fn add_foo<'buffer, P>(builder: FooBuilder<'buffer, P>) {
//   todo!()
// }

// impl<'buffer, Parent> FooBuilder<'buffer, Parent, FooA> {
//   fn a(self, value: impl Into<U64>) -> FooBuilder<'buffer, Parent, FooB> {
//     self.value.a = value.into();

//     FooBuilder {
//       value: self.value,
//       next: core::marker::PhantomData,
//       parent: core::marker::PhantomData,
//     }
//   }
// }

// impl<'buffer, Parent> FooBuilder<'buffer, Parent, FooB> {
//   fn b(
//     self,
//     value: impl core::iter::ExactSizeIterator<Item = u8>,
//   ) -> FooBuilder<'buffer, Parent, FooC> {
//     todo!()
//   }
// }

// impl<'buffer, Parent> FooBuilder<'buffer, Parent, FooC> {
//   fn c_builder(self) -> SliceBuilder<'buffer, FooBuilder<'buffer, Parent,
// Done>, Foo> {     todo!()
//   }
// }

// impl SliceBuilder {
//   fn next() ->
// }

// fn add_foo<Parent>(builder: FooBuilder<'buffer, Parent>) -> Parent {
// }

// // impl<'buffer, Parent, T> SliceBuilder<'buffer, Parent, T> {
// //   fn next(self) -> T::Builder<'buffer, SliceBuilder<'buffer, Parent, T>>
// { //     todo!
// //   }
// // }

// fn foo() {
//   let buffer: &[u8] = &[0; 100];

//   Foo::builder(buffer)
//     .a(100)
//     .b(&[1,2,3])
//     .c_builder(100)
//       .next()
//         .a(100)
//         .b(&[1,2,3])
//         .c_builder()
//           .done()
//         .done()
// }

// // slice
// // struct
```