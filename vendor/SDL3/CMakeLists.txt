# Game Vault (Xbox): SDL3 as a DLL, so the Xbox app can load the Xbox SDL3 (SDL3-uwp) in its place
option(Ymir_SDL_SHARED "Build the vendored SDL3 as a shared library" OFF)
if (Ymir_SDL_SHARED)
	set(SDL_STATIC OFF)
	set(SDL_SHARED ON)
else ()
	set(SDL_STATIC ON)
	set(SDL_SHARED OFF)
endif ()

set(SDL_ASSEMBLY ON)
if ("x86_64" IN_LIST ARCHITECTURES)
	set(SDL_MMX ON)
	set(SDL_SSE ON)
	set(SDL_SSE2 ON)
	set(SDL_SSE3 ${Ymir_AVX2})
	set(SDL_SSE4_1 ${Ymir_AVX2})
	set(SDL_SSE4_2 ${Ymir_AVX2})
	set(SDL_AVX ${Ymir_AVX2})
	set(SDL_AVX2 ${Ymir_AVX2})
	set(SDL_AVX512F OFF)  # not supported yet
endif ()

if ("arm64" IN_LIST ARCHITECTURES)
	set(SDL_ARMNEON ON)
endif ()

add_subdirectory(SDL)
