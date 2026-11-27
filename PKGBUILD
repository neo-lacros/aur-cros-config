# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-config
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS configuration library (libcros_config)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/chromeos-config'
license=('BSD-3-Clause')
depends=('cros-libbrillo' 'cros-libchrome' 'gcc-libs' 'glibc')
makedepends=('cros-common-mk' 'gn' 'ninja' 'clang' 'lld' 'llvm' 'compiler-rt' 'git' 'pkgconf' 'python')
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  local base=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0
  base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  [[ -d "${base}/tree/src/platform2/chromeos-config" ]] && _local_src_dir="${base}/tree/src/platform2/chromeos-config"
  [[ -z "${_local_src_dir}" && -d "${base}/src/platform2/chromeos-config" ]] && _local_src_dir="${base}/src/platform2/chromeos-config"
  [[ -z "${_local_src_dir}" && -d "${base}/platform2/chromeos-config" ]] && _local_src_dir="${base}/platform2/chromeos-config"
  [[ -z "${_local_src_dir}" && -d "${base}/chromeos-config" && -f "${base}/chromeos-config/BUILD.gn" ]] && _local_src_dir="${base}/chromeos-config"
  return 0
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    'config.json'
    'LICENSE'
  )
  sha256sums=(
    'faef1599ec451e4d713a173379e0634a3540fb30841bda0c96366d617920780f'
    'a6a03dff45a0e9613cd1c43475acf8ffda1be00624b3ee9fdb7d96a810daa653'
  )
else
  source=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
    'config.json'
    'LICENSE'
  )
  sha256sums=(
    'SKIP'
    'faef1599ec451e4d713a173379e0634a3540fb30841bda0c96366d617920780f'
    'a6a03dff45a0e9613cd1c43475acf8ffda1be00624b3ee9fdb7d96a810daa653'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2/chromeos-config"

  _resolve_local_src
  [[ -z "${_local_src_dir}" ]] || src_dir="${_local_src_dir}"

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"

  tar -C "${src_dir}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work" -xf -
}

build() {
  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar

  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg chromeos-config \
    --src "${srcdir}/work" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action deviterate

  sed \
    -e "s/@BSLOT@/${pkgver}/g" \
    -e "s:@INCLUDE_DIR@:/usr/include/chromeos:g" \
    "${srcdir}/work/libcros_config.pc.in" > "${srcdir}/out/libcros_config.pc"
}

package() {
  # Deterministic, explicit installation only.
  install -Dm755 "${srcdir}/out/out/Default/lib/libcros_config.so" \
    "${pkgdir}/usr/lib/libcros_config.so"
  install -Dm644 "${srcdir}/out/libcros_config.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libcros_config.pc"
  install -Dm644 "${srcdir}/work/libcros_config/cros_config.h" \
    "${pkgdir}/usr/include/chromeos/chromeos-config/libcros_config/cros_config.h"
  install -Dm644 "${srcdir}/work/libcros_config/cros_config_interface.h" \
    "${pkgdir}/usr/include/chromeos/chromeos-config/libcros_config/cros_config_interface.h"
  install -Dm644 "${srcdir}/work/libcros_config/fake_cros_config.h" \
    "${pkgdir}/usr/include/chromeos/chromeos-config/libcros_config/fake_cros_config.h"
  install -Dm644 "${srcdir}/config.json" \
    "${pkgdir}/etc/cros-arch/config.json"
  install -Dm644 "${srcdir}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
