## 🔍 Verificar o dispositivo que será criptografado

Use `lsblk` ou `fdisk -l` para identificar o disco ou partição:

```
# lsblk
```

-  Exemplo: `/dev/sdX` (substitua pelo seu dispositivo real)
-  ⚠️ **Atenção**: Isso apagará todos os dados da partição!

## 🧨 Inicializar o volume com LUKS

```
# cryptsetup -y -v luksFormat /dev/sdX --label "kRypt0"
```

## 🔓 Abrir o volume criptografado

```
# cryptsetup luksOpen /dev/sdX kRypt0
```

- `kRypt0` será o nome do mapeamento em `/dev/mapper/kRypt0`

## 🧱 Criar sistema de arquivos

```
# mkfs.ntfs -f -L kRypt0 /dev/mapper/kRypt0
```

- `-L kRypt0`: define o nome (`label`) do volume como **kRypt0**
-  Você pode usar outros tipos de sistema de arquivos: `ext4`, `xfs`, `btrfs`, etc.

## 📁 Criar ponto de montagem

```
# mkdir -p /media/kRypt0
```

## 📦 Montar o volume

```
# mount /dev/mapper/kRypt0 /media/kRypt0
```

## 🚪 Desmontar e fechar o volume

```
# umount /media/kRypt0
# cryptsetup luksClose kRypt0
```

## 🧾 Verificar informações do volume

```
# cryptsetup luksDump /dev/sdX
```