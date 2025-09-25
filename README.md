# Instalação do Vesto no Linux via Bottles

## Instalação no Bottles
1. Abra Garrafas e clique no ícone de mais.
2. Nomeie-o como "Vesto".
3. Defina o ambiente como Personalizado.
4. Mantenha a Arquitetura -> 64bit
5. Defina o Runner como Cafe9.7
6. Em Bottles, importe o arquivo de script de instalação para seu fork do Wine. Import Configuration -> Vesto_Config.yml
7. Clique Criar.

<img height="350" alt="image" src="/img.png" />

## Extrair WinMetadata
* Extraia na pasta drive_c/windows/system32/WinMetadata

## Substitua os dlls
1. Substitua a dll drive_c/windows/system32/mscoree.dll
2. Substitua a dll drive_c/windows/syswow64/mscoree.dll

## Configurações
1. Garrafas -> Configurações -> # Desempenho | Ativar Feral GameMode
2. Garrafas -> Configurações -> # Compatibilidade | Windows 10 -> Windows 11 *

## Instalar o CrystalReports
* Abra o Ferramentas Legado do Wine > Explorador > "encontre o arquivo CRRuntime_32bit_13_0_22.msi e instale"