Você pode criar um **volume criptografado dentro de um arquivo**, simulando um disco virtual seguro.

## 🧱 Criar o arquivo que será criptografado

```
sudo dd if=/dev/zero of=backup.img bs=1G count=1
```

- Cria um arquivo chamado `backup.img` com 1 GB de espaço preenchido com zeros.

- 📌 **Dica**: Para criar com 10 GB, use:

```
sudo dd if=/dev/zero of=backup.img bs=1G count=10
```

## 🔐 Inicializar com LUKS

```
sudo cryptsetup luksFormat backup.img
```

- ⚠️ Vai pedir confirmação: digite `YES` em letras maiúsculas.

## 🔓 Abrir o volume criptografado

```
sudo cryptsetup luksOpen backup.img backup
```

- Isso cria o mapeamento `/dev/mapper/backup`

## 🧰 Criar sistema de arquivos

```
sudo mkfs.ext4 /dev/mapper/backup
```

- Você pode usar `ext4`, `xfs`, `btrfs`, etc.

## 📦 Montar o volume

```
sudo mount /dev/mapper/backup /mnt
```

## 👤 Ajustar permissões para copiar arquivos

```
sudo chown -R $USER:$USER /mnt
```

- Isso dá ao seu usuário acesso total ao volume montado.

## 🚪 Desmontar e fechar o volume

```
sudo umount /mnt
sudo cryptsetup luksClose backup
```

## 🧮 Explicação dos parâmetros do `dd`

|Parâmetro|Função|
|---|---|
|`if=/dev/zero`|Fonte de dados: zeros (dados nulos)|
|`of=backup.img`|Arquivo que será criado|
|`bs=1G`|Tamanho de cada bloco: 1 gigabyte|
|`count=10`|Número de blocos: 10 → total de 10 GB|