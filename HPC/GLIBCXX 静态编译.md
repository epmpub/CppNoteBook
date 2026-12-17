all:
    g++ -O3 -DNDEBUG -std=c++26  -static-libstdc++ -static-libgcc   main.cpp -o simd_app