# Copyright (c) Meta Platforms, Inc. and affiliates.
# All rights reserved.
#
# This source code is licensed under the BSD-style license found in the
# LICENSE file in the root directory of this source tree.

# Builds the benchmark and max_ulp tools.
#
#   make                    clang++, AVX2 on x86_64, NEON on aarch64
#   make ISA=avx512         x86_64 with AVX512 (F/BW/VL/DQ)
#   make ISA=sve SVE_BITS=N aarch64 SVE with N-bit vectors (128 ... 2048)
#   make CXX=g++            any other compiler
#   make clean

ifeq ($(origin CXX),default)
CXX := clang++
endif
CXXFLAGS ?= -std=c++20 -O2
LDLIBS += -lpthread

ARCH := $(shell uname -m)
ifeq ($(ARCH),x86_64)
ISA ?= avx2
else
ISA ?= neon
endif

ISA_FLAGS_avx2 := -mavx2 -mfma
ISA_FLAGS_avx512 := -mavx512f -mavx512bw -mavx512vl -mavx512dq -mfma \
	-DMATHLIB_AVX512
ISA_FLAGS_neon :=
ISA_FLAGS_sve := -march=armv8.2-a+sve -msve-vector-bits=$(SVE_BITS) \
	-DMATHLIB_SVE

ifeq ($(filter $(ISA),avx2 avx512 neon sve),)
$(error unknown ISA '$(ISA)'; use avx2, avx512, neon or sve)
endif
ifeq ($(ISA)-$(SVE_BITS),sve-)
$(error ISA=sve needs the vector length: SVE_BITS=128, 256, 512, 1024 or 2048)
endif

PROGRAMS := benchmark max_ulp
HEADERS := functions.h $(wildcard ../*.h ../*/*.h)

all: $(PROGRAMS)

$(PROGRAMS): %: %.cpp $(HEADERS)
	$(CXX) $(CXXFLAGS) $(ISA_FLAGS_$(ISA)) $< -o $@ $(LDFLAGS) $(LDLIBS)

clean:
	rm -f $(PROGRAMS)

.PHONY: all clean
