# CentOS6.10

Este repositorio tem o repositorio vault do centOS 6.10, copie para a pasta /etc/yum.repos.d/ e limpe o cache do yum e atualize.

```bash
yum clean all
yum update
```

## grub.conf

O repositório também contém um `grub.conf` de exemplo para a inicialização da sua instância. O destino dele é `/boot/grub/grub.conf`. Faça uma cópia do arquivo atual antes de substituir:

```bash
cp /boot/grub/grub.conf /boot/grub/grub.conf.bak
cp grub.conf /boot/grub/grub.conf
```

Use o `blkid` para ver o UUID da partição raiz (`/`):

```bash
blkid
```

Antes de reiniciar, ajuste as linhas `kernel` em `/boot/grub/grub.conf`:

- **Linha 16** (kernel 2.6.32-754.35.1): troque o valor de `root=UUID=2d0f2d55-672b-4c05-8eba-9421dd808ad7` pelo UUID da sua partição raiz.
- **Linha 20** (kernel 2.6.32-696): troque `root=/dev/sda1` se a sua partição raiz for outra. Também dá para usar `root=UUID=` com o mesmo UUID.

Confira também se as versões de kernel nas linhas `kernel` e `initrd` existem na sua pasta `/boot`:

```bash
ls /boot/vmlinuz-* /boot/initramfs-*
```
