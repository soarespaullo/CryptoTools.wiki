### 🔍 Identificar o HD

Use `lsblk` para identificar o disco correto com base no tamanho:

```
lsblk
```
Exemplo: `/dev/sdX` (substitua pelo seu dispositivo real)

* ⚠️ **Atenção:** Esses comandos são destrutivos e apagarão os dados do disco!
* 🧼 **Zero Fill** Controlado (Limpeza Rápida)

Apaga a tabela de partições e assinaturas antigas gravando zeros nos primeiros `400MB`:

```
dd if=/dev/zero of=/dev/sdX bs=4M count=100 status=progress
```

### 🗺️ Criar a Nova Estrutura (cfdisk)

Abra o gerenciador visual para criar a partição:

```
cfdisk /dev/sdX
```

* Select label type: Escolha **(GPT Moderno)** ou **(MBR antigo)**.

* Criar partição: Vá em **[ New ]**, defina o tamanho e dê Enter.

* Salvar: Vá em **[ Write ]**, digite **yes** e confirme.

* Sair: Selecione **[ Quit ]**.

## ⚡ Formatação Rápida

* Formate a nova partição criada (ex: `/dev/sdX1`) aplicando uma etiqueta e o modo rápido:

🐧 Para uso no Linux (EXT4 Rápido):

```
mkfs.ext4 -F -L "MEU_HD" /dev/sdX1
```

🪟 Para uso no Windows (NTFS Rápido):

```
mkfs.ntfs -Q -L "MEU_HD" /dev/sdX1
```
💾 Para compatibilidade geral/Pen drives (FAT32 Rápido):

```
mkfs.vfat -F 32 -n "MEU_HD" /dev/sdX1
```

🏁 Pronto! O disco foi limpo, particionado e formatado com sucesso.