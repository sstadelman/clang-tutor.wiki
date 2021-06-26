Execution commands

```
cmake UMLASTWalker
make UMLASTWalker

$CLANG_DIR/clang -cc1 \
 -load ./libUMLASTWalker.dylib \
 -plugin uml-ast-walker \
 $CLANG_TUTOR_DIR/test/HelloWorld-basic.cpp
```