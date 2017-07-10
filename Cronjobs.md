## Crontab integration

    0    6  *   *   *      php /var/www/bin/console pm:tool:cron -r daily_morning    --env=prod > /dev/null 2>&1
    0    3  *   *   *      php /var/www/bin/console pm:tool:cron -r daily_night      --env=prod > /dev/null 2>&1
    *    *  *   *   *      php /var/www/bin/console pm:tool:cron -r one_minute       --env=prod > /dev/null 2>&1
    0    *  *   *   *      php /var/www/bin/console pm:tool:cron -r one_hour         --env=prod > /dev/null 2>&1
    */5  *  *   *   *      php /var/www/bin/console pm:tool:cron -r five_minutes     --env=prod > /dev/null 2>&1

## Cronjob Listener

**services.yml**

    acme.listener.your_cronjob_listener:
        class: AcmeBundle\Listener\YourCronjobListener
        tags:
            - { name: kernel.event_listener, event: pm__tool.framework_events.cron_event, method: onEveryMinuteRepeated, priority: 1 }

**YourCronjobListener.php**

    /**
     * Every Minute
     *
     * @param CronEvent $event
     *
     * @return null
     */
    public function onEveryMinuteRepeated(CronEvent $event)
    {
        if (false === $event->isExecuting($this, CronEvent::REPEATED_EVERY_MINUTE)) {
            return null;
        }
        /* Your code */
    }

## Debugging

You can call your Listener without any other:

    php bin/console pm:tool:cron --target=YourCronjobListener