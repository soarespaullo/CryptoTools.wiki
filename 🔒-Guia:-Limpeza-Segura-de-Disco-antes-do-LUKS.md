Antes de aplicar criptografia com `cryptsetup luksFormat`, é recomendado limpar o disco para remover dados antigos e metadados. O método depende se você está usando **HD** ou **SSD**.

# 💽 HDs (discos mecânicos)

### Opções seguras

- Sobrescrever com zeros (rápido, mas básico):

```
# dd if=/dev/zero of=/dev/sdX bs=1M status=progress
```
- Sobrescrever com dados aleatórios (lento, mas completo):

```
# dd if=/dev/urandom of=/dev/sdX bs=1M status=progress
```

- Sobrescrever com dados aleatórios (mais seguro):

```
# shred -v -n 3 /dev/sdX
```

- Remover apenas metadados de partições:

```
# wipefs -a /dev/sdX
```

# ⚡ SSDs (discos de estado sólido)

⚠️ Não use **dd** ou **shred** em SSDs — isso causa desgaste desnecessário.


### Métodos recomendados

- Descartar blocos (TRIM):

```
# blkdiscard /dev/sdX
```

- Remover metadados de partições:

```
# wipefs -a /dev/sdX
```

- Secure Erase (comando interno do SSD):

```
# hdparm --user-master u --security-set-pass p /dev/sdX
# hdparm --security-erase p /dev/sdX
```

- (depende do suporte do SSD e pode variar conforme fabricante)