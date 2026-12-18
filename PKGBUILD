pkgname=example-user-env
pkgver=20261218
pkgrel=1
pkgdesc='Sets up global user environment'
arch=('any')   # x86_64, any
license=(GPL)
url='https://github.com/systemofapwne/example4aurcache'
depends=(
  'systemd' 
  'openssh' 
  'xdg-desktop-portal'
  'xdg-desktop-portal-gtk'
  'xdg-desktop-portal-kde'
)

backup=(etc/profile.d/40-path.sh)
install=env.install

source=(  '40-path.sh' '50-editor.sh' '50-gpg.sh' 
          '50-gtk-use-portal.conf' '50-ssh-agent.conf'
          'ssh-agent-ttl.conf'
)
sha256sums=('2ef6b11c340b445d2366f891552fafea2e42f9e205610c358253a445850ad6d9'
            '9fde886b7e06650c2de52f8c86d3031d7f82422051f25421c9a1069c908b646e'
            'c56b0f6a954c066cb92672b61f01a316bb85ecb0afaf3759606be360736a105a'
            '85b2d8bb90e2380613102175953db033352442d14bbcadad5bec3f44bf5e97e4'
            '6d403c008d3231b8c453b3cb3730c0722b3cc58435bcd3444271f7810648b867'
            'f4e1882c7c74ab6f7764d97824406fea7124f4f4221b5a85d07f4cdab23e2255')

pkgver() {
  date +%Y%m%d
}


package() {
    # environment.d
    install -d                            "${pkgdir}/etc/environment.d/"
    ln -s /etc/environment                "${pkgdir}/etc/environment.d/00-environment.conf"
    install -Dm644 50-gtk-use-portal.conf "${pkgdir}/etc/environment.d/"
    install -Dm644 50-ssh-agent.conf      "${pkgdir}/etc/environment.d/"
    
    # profile.d
    install -Dm644 40-path.sh   -t        "${pkgdir}/etc/profile.d/"
    install -Dm644 50-editor.sh -t        "${pkgdir}/etc/profile.d/"
    install -Dm644 50-gpg.sh    -t        "${pkgdir}/etc/profile.d/"
    
    # systemd/user
    install -Dm644 ssh-agent-ttl.conf  -t "${pkgdir}/usr/lib/systemd/user/ssh-agent.service.d/"
}
