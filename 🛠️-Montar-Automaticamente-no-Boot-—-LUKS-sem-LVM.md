# 🛠️ Montar Automaticamente no Boot — LUKS sem LVM

---

### 🔓 Abrir a partição criptografada

```
# cryptsetup luksOpen /dev/sdX kRypt0
```

### 📁 Criar diretórios de montagem

```
# mkdir -p /media/{Backup,kRypt0}
```

### 📦 Montar a partição

```
# mount /dev/mapper/kRypt0 /media/kRypt0
```

### 🔐 Gerar arquivo de chave segura

```
# dd if=/dev/urandom of=/root/kRypt0 bs=4096 count=1
```

### 🔑 Adicionar a chave ao volume LUKS

```
# cryptsetup luksAddKey /dev/sdX /root/kRypt0
Será solicitada a passphrase atual para autorizar a adição.
```

### 🔒 Proteger o arquivo de chave

```
# sudo su -
# chmod 0400 /root/kRypt0
# exit
```

### 🧾 Configurar `/etc/crypttab`

```
# vim /etc/crypttab
kRypt0  /dev/sdX    /root/kRypt0    luks
```
### 📂 Configurar `/etc/fstab`

```
# vim /etc/fstab
/dev/mapper/kRypt0  /media/kRypt0   ntfs    defaults    0   0
```
- Ajuste o tipo de sistema de arquivos (`ext4`, `xfs`, `etc`.) conforme necessário.

### 🧪 Teste manualmente antes de reiniciar.

```
# cryptsetup luksOpen /dev/sdX kRypt0 --key-file /root/kRypt0
# mount /dev/mapper/kRypt0 /media/kRypt0
```
- Se funcionar, o sistema deve conseguir montar automaticamente no boot.

### 🔁 Reiniciar o sistema

```
# reboot
```

### ✅ Verificar se foi montado corretamente

```
# mount | grep media
```
