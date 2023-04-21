# Logger Templates
## Handler
### basic-logger-handler.tpl.php
```
{{php}}
declare(strict_types=1);

namespace {{namespace}};

use Monolog\Logger;
use Magento\Framework\Logger\Handler\Base;

class {{class_name}} extends Base
{
    /**
     * Logging level
     * @var int
     */
    protected $loggerType = Logger::INFO;

    /**
     * File name
     * @var string
     */
    protected $fileName = '/var/log/{{log_filename}}';
}
```
## Logger
### basic-logger.tpl.php
```
{{php}}
declare(strict_types=1);

namespace {{namespace}};

class {{class_name}} extends \Monolog\Logger
{
}
```
### logger-with-scope-config-interface.tpl.php
```
{{php}}
declare(strict_types=1);

namespace {{namespace}};

use Magento\Framework\App\Config\ScopeConfigInterface;

class {{class_name}} extends \Monolog\Logger
{
    /**
     * Path to system config
     */
    const LOGGING_ENABLED_CONFIG_PATH = '';

    /**
     * @param string $name
     * @param ScopeConfigInterface $scopeConfig
     * @param array $handlers
     * @param array $processors
     */
    public function __construct(
        string $name,
        private readonly ScopeConfigInterface $scopeConfig,
        array $handlers = [],
        array $processors = []
    ) {
        parent::__construct($name, $handlers, $processors);
    }

    /**
     * {@inheritdoc}
     */
    public function info($message, array $context = []): bool
    {
        if ($this->isLoggingEnabled()) {
            return parent::info($message, $context);
        }
        return false;
    }

    /**
     * {@inheritdoc}
     */
    public function error($message, array $context = []): bool
    {
        if ($this->isLoggingEnabled()) {
            return parent::error($message, $context);
        }
        return false;
    }

    /**
     * @return bool
     */
    private function isLoggingEnabled(): bool
    {
        return (bool) $this->scopeConfig->getValue(self::LOGGING_ENABLED_CONFIG_PATH);
    }
}
```
### logger-with-scope-config-interface-7-4.tpl.php
```
{{php}}
declare(strict_types=1);

namespace {{namespace}};

use Magento\Framework\App\Config\ScopeConfigInterface;

class {{class_name}} extends \Monolog\Logger
{
    /**
     * Path to system config
     */
    const LOGGING_ENABLED_CONFIG_PATH = '';

    private ScopeConfigInterface $scopeConfig;

    /**
     * @param string $name
     * @param ScopeConfigInterface $scopeConfig
     * @param array $handlers
     * @param array $processors
     */
    public function __construct(
        string $name,
        ScopeConfigInterface $scopeConfig,
        array $handlers = [],
        array $processors = []
    ) {
        parent::__construct($name, $handlers, $processors);
        $this->scopeConfig = $scopeConfig;
    }

    /**
     * {@inheritdoc}
     */
    public function info($message, array $context = []): bool
    {
        if ($this->isLoggingEnabled()) {
            return parent::info($message, $context);
        }
        return false;
    }

    /**
     * {@inheritdoc}
     */
    public function error($message, array $context = []): bool
    {
        if ($this->isLoggingEnabled()) {
            return parent::error($message, $context);
        }
        return false;
    }

    /**
     * @return bool
     */
    private function isLoggingEnabled(): bool
    {
        return (bool) $this->scopeConfig->getValue(self::LOGGING_ENABLED_CONFIG_PATH);
    }
}
```
### logger-with-scope-config-interface-void-return.tpl.php
```
{{php}}

declare(strict_types=1);

namespace {{namespace}};

use Magento\Framework\App\Config\ScopeConfigInterface;

class {{class_name}} extends \Monolog\Logger
{
    /**
     * Path to system config
     */
    public const LOGGING_ENABLED_CONFIG_PATH = '';

    /**
     * @param string $name
     * @param \Magento\Framework\App\Config\ScopeConfigInterface $scopeConfig
     * @param array $handlers
     * @param array $processors
     */
    public function __construct(
        string $name,
        private readonly ScopeConfigInterface $scopeConfig,
        array $handlers = [],
        array $processors = []
    ) {
        parent::__construct($name, $handlers, $processors);
    }

    /**
     * {@inheritdoc}
     */
    public function info($message, array $context = []): void
    {
        if ($this->isLoggingEnabled()) {
            return parent::info($message, $context);
        }
    }

    /**
     * {@inheritdoc}
     */
    public function error($message, array $context = []): void
    {
        if ($this->isLoggingEnabled()) {
            parent::error($message, $context);
        }
    }

    /**
     * @return bool
     */
    private function isLoggingEnabled(): bool
    {
        return (bool) $this->scopeConfig->getValue(self::LOGGING_ENABLED_CONFIG_PATH);
    }
}

```