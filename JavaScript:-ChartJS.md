## Assets

Include charts as divs:

    <div class="pm-chartjs" data-src="[...]" data-type="line" data-height="400"></div>

Load needed scripts:

    {% block javascript %}
        {{ parent() }}
    
        {% include "PMToolBundle:module:nonblocking_scripts.html.twig" with {'assets': [
        asset('bundles/pmtool/vendor/chartjs/2.5.0/Chart.bundle.min.js'),
        asset('bundles/app/js/server-statistic.js')
        ]} %}
    {% endblock %}

Your custom script could look like this:

    (function ($) {
    
        $.fn.pmCustomStatistic = function () {
            $(this).each(function () {
                var _element = this;
    
                /**
                 * Core
                 * @type {{debug, load, init}}
                 */
                var core = function () {
                    "use strict";
    
                    return {
                        /**
                         * Debug
                         * @param message
                         */
                        debug: function (message) {
                            pmUtil.debug('{pmCustomStatistic} ' + message);
                        },
                        /**
                         * Load
                         */
                        load: function () {
                            core.debug('core.load()');
    
                            $.get($(_element).data('src'), {}, function (data) {
                                $(_element).html('<canvas height="' + $(_element).data('height') + '"></canvas>');
    
                                new Chart($(_element).find('canvas')[0], {
                                    type: $(_element).data('type'),
                                    data: data,
                                    options: {
                                        maintainAspectRatio: false,
                                        scales: {
                                            yAxes: [{
                                                ticks: {
                                                    beginAtZero: true
                                                }
                                            }]
                                        }
                                    }
                                });
                            }, 'json');
                        },
                        /**
                         * Init
                         */
                        init: function () {
                            core.debug('core.init()');
    
                            pmUtilLoading.startInline($(_element));
                            core.load();
                        }
                    };
                }();
    
                core.init();
            });
        };
    
    }(jQuery));
    
    $(document).ready(function () {
        $('.pm-chartjs').pmCustomStatistic();
    });


## Controller

    $dataSet = new DataSet('Label');

    $config = new DataSetConfig();
    $config
        ->setLineTension(0)
        ->setBorderWidth(3)
        ->setPointRadius(1)
        ->setPointHitRadius(5)
        ->setPointBorderColor('rgb(53, 152, 220)')
        ->setBorderColor('rgb(53, 152, 220)')
        ->setBackgroundColor('rgba(53, 152, 220, 0.1)');

    foreach ($statistics as $day => $statistic) {
        $data = new Data($statistic);
        
        $dataSet->addData($data);
    }

    $dataObject = new DataObject(
        [
            'Monday',
            'Tuesday',
            'Wednesday',
            ...
        ],
        [
            $dataSet->export($config),
        ]
    );

    return new JsonResponse($dataObject->export());