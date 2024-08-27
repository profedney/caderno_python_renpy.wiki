# Caderno Pyhon e REnpy


## Índice

1. [Verificando se o Python está instalado no Windows](#verificando-se-o-python-está-instalado-no-windows)
2. [Como instalar o Python no Windows](#como-instalar-o-python-no-windows)
3. [Instalando a extensão Python no Visual Studio Code](#instalando-a-extensão-python-no-visual-studio-code)
4. [Criando e executando um programa "Olá Mundo"](#criando-e-executando-um-programa-olá-mundo)
5. [Entendendo Variáveis em Python](#entendendo-variáveis-em-python)

---

## Verificando se o Python está instalado no Windows

1. Abra o Prompt de Comando.
   - Pressione `Windows + R`, digite `cmd` e pressione `Enter`.

2. No Prompt de Comando, digite o seguinte comando:

   ```
   python --version
   ```

3. Se o Python estiver instalado, você verá a versão instalada, por exemplo, `Python 3.12.1`.

4. Caso o comando retorne um erro ou uma mensagem indicando que o Python não foi encontrado, você precisará instalá-lo. Siga para a próxima seção.

## Como instalar o Python no Windows

1. Acesse o site oficial do Python: [python.org](https://www.python.org).

2. Na página inicial, clique em **Downloads** e baixe a versão mais recente do Python para Windows.

3. Execute o instalador que você acabou de baixar.

4. **Importante**: Na tela de instalação, marque a opção **Add Python 3.x to PATH**. Isso garantirá que você possa executar comandos Python a partir de qualquer diretório no Prompt de Comando.

5. Clique em **Install Now** e aguarde a conclusão da instalação.

6. Para verificar se a instalação foi bem-sucedida, repita os passos da seção anterior para verificar a versão do Python.

## Instalando a extensão Python no Visual Studio Code

1. Abra o [Visual Studio Code](https://code.visualstudio.com/).

2. Vá para a aba de **Extensões**. Você pode acessá-la clicando no ícone de quatro quadrados no lado esquerdo ou usando o atalho `Ctrl + Shift + X`.

3. Na barra de busca, digite `Python` e selecione a extensão oficial da Microsoft.

4. Clique em **Install** para instalar a extensão.

5. Depois de instalada, a extensão fornecerá funcionalidades como realce de sintaxe, linting, execução de scripts Python, e muito mais.

## Criando e executando um programa "Olá Mundo"

1. No Visual Studio Code, crie um novo arquivo.
   - Vá em **File > New File** ou use o atalho `Ctrl + N`.

2. Salve o arquivo com a extensão `.py`.
   - Vá em **File > Save As** e salve o arquivo como `ola_mundo.py`.

3. No arquivo `ola_mundo.py`, digite o seguinte código:

   ```python
   print("Olá, Mundo!")
   ```

4. Para executar o código, você pode:
   - Usar o terminal integrado do VSCode. Abra o terminal com `Ctrl + ` (crase).
   - Digite o comando:

     ```
     python ola_mundo.py
     ```

   - Ou, clique no botão **Run** no canto superior direito do VSCode.

5. Se tudo estiver configurado corretamente, você verá a saída `Olá, Mundo!` no terminal.

## Entendendo Variáveis em Python

Variáveis são usadas para armazenar dados em um programa. Em Python, não é necessário declarar o tipo da variável; ele é inferido automaticamente.

### Exemplo Básico

```python
# Atribuindo valores a variáveis
mensagem = "Olá, Mundo!"
numero = 10
preco = 19.99

# Exibindo os valores das variáveis
print(mensagem)  # Saída: Olá, Mundo!
print(numero)    # Saída: 10
print(preco)     # Saída: 19.99
```

### Tipos de Variáveis

- **String (`str`)**: Armazena textos.
  ```python
  nome = "Python"
  ```

- **Inteiro (`int`)**: Armazena números inteiros.
  ```python
  idade = 25
  ```

- **Ponto flutuante (`float`)**: Armazena números decimais.
  ```python
  altura = 1.75
  ```

- **Booleano (`bool`)**: Armazena valores `True` ou `False`.
  ```python
  ativo = True
  ```

### Exemplo Prático

```python
# Armazenando informações
nome = "Alice"
idade = 30
altura = 1.68
ativo = True

# Exibindo informações
print("Nome:", nome)       # Saída: Nome: Alice
print("Idade:", idade)     # Saída: Idade: 30
print("Altura:", altura)   # Saída: Altura: 1.68
print("Ativo:", ativo)     # Saída: Ativo: True
```
