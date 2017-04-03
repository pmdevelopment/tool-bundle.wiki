## Entity

    use PM\Bundle\ToolBundle\Entity\Config as CoreConfig;
    use Doctrine\ORM\Mapping as ORM;
    
    /**
     * Class Config
     *
     * @package AppBundle\Entity
     *
     * @ORM\Entity(repositoryClass="PM\Bundle\ToolBundle\Framework\Repositories\ConfigRepository")
     * @ORM\Table(name="app_config")
     */
    class Config extends CoreConfig
    {
         const TYPE_MAIL = 'config.mail';
    }

## Doctrine

    php bin/console doctr:migr:diff
    php bin/console doctr:migr:migr

## Usage

Call `AppBundle\Entity\Config::getKeysAvailable()` to get all keys identified by constants. You should use translations to implement your key into templates.

