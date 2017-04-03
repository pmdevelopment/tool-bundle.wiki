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
    
    }