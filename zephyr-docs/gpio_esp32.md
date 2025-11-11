Notas:  Victor fez a parte das Structs e todas as funções até `gpio_esp32_port_set_bits_raw`. Eu (Evandro) fiz as outras funções e a parte inicial de macros, que embora sejam específicos da linguagem C, são pouco utilizados, então achei útil fazer uma breve explicação sobre como eles funcionam.
Na parte das Structs, deixamos os nomes das variáveis destacados. E no cabeçalho das funções, o mesmo acontece com o nome delas.

# Macros \#IF
 `#if, #ifdef, #ifndef, #elif, #else, #endif` são instruções de pré-compilação, isto é: antes do compilador compilar o código todo, ele procura por estas instruções, se encontrar, ele faz o seguinte:
 - `#if defined(MACRO)` adiciona o bloco de código seguinte ao código original (que irá ser compilado em seguida).
 - `ifdef MACRO` é a mesma coisa do primeiro, sendo que não usa a função `defined`.
 - `#else e #elif` possuem a exata mesma função do else e do else if.
 - `#ifndef` é basicamente uma versão do else sem utilizar a função `defined`.
 - `#endif` serve para fechar o bloco `#ifdef` ou `#if`.
Resumindo: é basicamente um if normal, sendo que se a condição for satisfeita, ao invés de executar o bloco de código, ele adiciona o bloco ao código principal, que será compilado na próxima etapa do compilador. Caso a condição não seja satisfeita, o bloco de código não será executado.

# Structs:
## **gpio_esp32_config**
- struct gpio_driver_config `drv_cfg
- gpio_dev_t \*const `gpio_base
- gpio_dev_t \*const `gpio_dev
- const int `gpio_port

## **gpio_esp32_data**
- struct gpio_driver_data `common
- sys_slist_t `cb

# Funções

## static inline bool `rtc_gpio_is_valid_gpio`(uint32_t gpio_num)

Essa função verifica se o número do pino informado pertence ao conjunto especial de GPIOs RTC do ESP32. Esses pinos são usados para modos de economia de energia e continuam funcionais mesmo durante o deep sleep. Assim, quando um pino RTC é passado, a função retorna `true`, indicando que ele é válido para esse tipo de operação. Caso contrário, retorna `false`.

## static inline bool `gpio_pin_is_valid`(uint32_t pin)

Aqui o objetivo é garantir que o número do pino realmente existe no hardware do ESP32. Ela checa se o valor está dentro do intervalo permitido e impede o uso de pinos reservados ou inexistentes, o que evita falhas na configuração. Se o pino for válido, a função devolve `true`; se não, `false`.
## static inline bool `gpio_pin_is_output_capable`(uint32_t pin)

Nem todos os pinos do ESP32 podem funcionar como saída — alguns, como os de 34 a 39, são apenas de entrada. Essa função serve justamente para identificar isso. Ao receber o número do pino, ela verifica se ele suporta operação como saída digital e retorna `true` apenas para os que têm essa capacidade.
## static int IRAM_ATTR `gpio_esp32_config`(const struct device \*dev, gpio_pin_t pin, gpio_flags_t flags)

Essa é a função principal de configuração dos GPIOs. Ela define se o pino será entrada, saída, se terá resistores de pull-up ou pull-down, modo open-drain, interrupções e assim por diante. O uso do atributo `IRAM_ATTR` faz com que ela rode direto da memória IRAM, permitindo execução mais rápida e segura em contextos críticos, como interrupções.
## static int `gpio_esp32_port_get_raw`(const struct device \*port, uint32_t \*value)

Responsável por ler o estado lógico atual (alto ou baixo) de todos os pinos de uma porta. O valor é armazenado em `*value`, onde cada bit representa um pino. É uma forma rápida e direta de obter o estado de vários GPIOs de uma vez, útil para leituras em lote.
## static int `gpio_esp32_port_set_masked_raw`(const struct device \*port, uint32_t mask, uint32_t value)

Permite alterar apenas alguns pinos de uma porta, definidos pela máscara `mask`. Os bits marcados na máscara são atualizados de acordo com `value`, sem afetar os outros pinos. Essa abordagem é útil quando se quer controlar grupos de GPIOs de forma seletiva e eficiente.
## static int `gpio_esp32_port_set_bits_raw`(const struct device \*port, uint32_t pins)

Coloca em nível lógico alto todos os pinos indicados em `pins`. A operação é feita diretamente sobre os registradores de saída, o que garante uma execução muito rápida. É como fazer vários `digitalWrite(HIGH)` de uma só vez.

## static int `gpio_esp32_port_clear_bits_raw`(const struct device \*port, uint32_t pins)

Faz o oposto da função anterior: define em nível lógico baixo todos os pinos listados em `pins`. Também atua diretamente sobre os registradores e é ideal para desligar vários pinos simultaneamente de forma eficiente.

## static int `gpio_esp32_port_toggle_bits`(const struct device \*port, uint32_t pins)

Alterna o estado lógico dos pinos indicados — o que está em 1 vira 0 e vice-versa. Internamente, ela lê o registrador de saída, inverte apenas os bits correspondentes e grava o novo valor. Essa função é usada quando a aplicação chama `gpio_port_toggle_bits()` da API pública do Zephyr.

## static int `convert_int_type`(enum gpio_int_mode mode, enum gpio_int_trig trig)

O ESP32 possui seus próprios modos e registradores de interrupção, diferentes dos do Zephyr. Essa função traduz o tipo de interrupção configurado na API do Zephyr para o formato aceito pelo hardware do ESP32. Assim, ela garante que o driver e o chip “falem a mesma língua” na hora de lidar com triggers.

## static int `gpio_esp32_pin_interrupt_configure`(const struct device \*port, gpio_pin_t pin, enum gpio_int_mode mode, enum gpio_int_trig trig)

Define quando e como um pino vai gerar interrupções — se será por borda de subida, descida, ambas ou por nível lógico. Ela primeiro chama `convert_int_type()` para traduzir o tipo de trigger e, em seguida, configura os registradores de interrupção do hardware. Também pode habilitar ou desabilitar o disparo e associar uma função de callback ao evento.

## static int `gpio_esp32_manage_callback`(const struct device \*dev, struct gpio_callback \*callback, bool set)

Gerencia a lista de callbacks de interrupção associadas a uma porta GPIO. Quando `set` é verdadeiro, adiciona uma callback; quando é falso, remove. O Zephyr mantém essas callbacks em uma lista encadeada, e essa função serve de interface para as APIs públicas `gpio_add_callback()` e `gpio_remove_callback()`.

## static uint32_t `gpio_esp32_get_pending_int`(const struct device \*dev)

Lê os registradores de status de interrupção (`GPIO_STATUS`, `GPIO_STATUS1`, etc.) para identificar quais pinos possuem interrupções pendentes. Retorna um bitmask onde cada bit em 1 representa um pino que ainda precisa ser tratado. É usada pelo sistema interno do Zephyr para processar interrupções de forma agrupada.

## static void IRAM_ATTR `gpio_esp32_fire_callbacks`(const struct device \*dev)

Executa as funções de callback registradas para os pinos que dispararam interrupções. Como tem o atributo `IRAM_ATTR`, roda diretamente da IRAM, o que a torna segura para ser usada dentro do contexto de interrupção. Ela lê as flags pendentes, aciona as callbacks correspondentes e, ao final, limpa os registros de status.

## static void `gpio_esp32_isr`(void \*param);

É o manipulador de interrupções de hardware do ESP32. Quando uma interrupção ocorre, essa função identifica qual pino a gerou, chama `gpio_esp32_fire_callbacks()` para executar as rotinas de tratamento e limpa os bits de status para reconhecer a interrupção. O parâmetro `param` normalmente aponta para o dispositivo GPIO associado.

## static int `gpio_esp32_init`(const struct device \*dev)

Realiza a inicialização do módulo GPIO no ESP32. Configura registradores básicos como `GPIO.out` e `GPIO.enable`, registra a função `gpio_esp32_isr` no sistema de interrupções do Zephyr e prepara a estrutura interna para callbacks. Pode também ajustar clocks e definir estados padrão dos pinos.

## static `DEVICE_API`(gpio, gpio_esp32_driver_api)

Essa macro conecta o driver do ESP32 à API genérica de GPIO do Zephyr. Ela cria uma tabela (`struct gpio_driver_api`) com ponteiros para as funções do driver, como `pin_configure`, `port_get_raw` e `pin_interrupt_configure`. É por meio dela que o kernel sabe quais funções específicas chamar para esse hardware.


---
