# Exemplo de uso da USART em modo polling com printf e scanf no kit Nucleo-F334R8

É necessário incluir a biblioteca stdio

```C
#include<stdio.h>
```

A função _write habilita o uso do printf

```C
// Habilita o uso do printf para enviar dados pelo UART
void _write(int file, char *ptr, int len) {
    // Transmit the data over UART
    HAL_UART_Transmit(&huart2, (uint8_t*)ptr, len, HAL_MAX_DELAY);
}
```

A função _read habilita o uso do scanf

```C
// Habilita o uso do scanf para ler dados do UART
int _read(int file, char *ptr, int len) {
    // Receber dados do UART byte a byte até encontrar uma nova linha
    int bytes_read = 0;
    uint8_t ch;
    // Bloqueante
    while (bytes_read < len) {
        if (HAL_UART_Receive(&huart2, &ch, 1, HAL_MAX_DELAY) == HAL_OK) {
            ptr[bytes_read++] = ch;
            HAL_UART_Transmit(&huart2, &ch, 1, HAL_MAX_DELAY); //Echo
            
            if (ch == '\n' || ch == '\r') {
                break; // Para na nova linha
            }
        } else {
            break;
        }
    }
    
    return bytes_read; // Retorna a quantidade de bytes lidos
}
```