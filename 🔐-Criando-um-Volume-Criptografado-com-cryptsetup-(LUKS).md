## 🔍 Verificar o dispositivo que será criptografado

Use `lsblk` ou `fdisk -l` para identificar o disco ou partição:

```
lsblk
```

-  Exemplo: `/dev/sdX` (substitua pelo seu dispositivo real)
-  ⚠️ **Atenção**: Isso apagará todos os dados da partição!

## 🧨 Inicializar o volume com LUKS

```
# cryptsetup -y -v luksFormat /dev/sdX --label "kRypt0"
```

## 🔓 Abrir o volume criptografado

```
# cryptsetup luksOpen /dev/sdX backup
```

- `backup` será o nome do mapeamento em `/dev/mapper/backup`

## 🧱 Criar sistema de arquivos

```
# mkfs.ntfs -f -L backup /dev/mapper/backup
```

- `-L backup`: define o nome (`label`) do volume como **backup**
-  Você pode usar outros tipos de sistema de arquivos: `ext4`, `xfs`, `btrfs`, etc.
## 📁 Criar ponto de montagem

```
# mkdir -p /media/backup
```

## 📦 Montar o volume

```
# mount /dev/mapper/backup /media/backup
```

## 🚪 Desmontar e fechar o volume

```
# umount /media/backup
# cryptsetup luksClose backup
```

## 🧾 Verificar informações do volume

```
# cryptsetup luksDump 
```