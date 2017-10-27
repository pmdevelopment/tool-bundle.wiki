## pmBootbox

### Setup

Include pmUtil and enable pmBootbox

    <script type="text/javascript" src="{{ asset('bundles/pmtool/module/pm-util/pm-util.js') }}"></script>
    <script type="text/javascript">
        pmUtil.config.module.bootbox.enabled = true;
        {% if app.debug %}
        pmUtil.config.debugging = true;
        {% endif %}
    </script>

Now you can define links as dialog:

    <a class="pm-bootbox" href="{{ path('acme_default_index') }}">
        <i class="fa fa-download"></i> Stuff
    </a>

If the loaded dialog contains a **<form>** the buttons will be "Save" and "Cancel" and submit the form by ajax request. Other content can beclosed by "OK" Button.

### Config

Some options are given by attributes

| Attribute          |  Default  | Available                                                          |
|--------------------|:---------:|--------------------------------------------------------------------|
| data-submit        | undefined | Use "form" to submit dialog to page instead of ajax.               |
| data-button-submit | undefined | Override "Save" button text for form dialogs.                      |
| data-hidden        | hidden    | Class to be removed from link when initialized                     |
| data-recursive     | null      | Use e.g. ".pm-bootbox" to enable pmBootbox links in loaded content |

And there are some usefull classes

| Class    | Feature                                                                 |
|----------|-------------------------------------------------------------------------|
| hidden   | Link is hidden until the onClick event is added.                        |
| disabled | If your link uses "btn" classes you can use disabled instead of hidden. |
| large    | Opening dialog will be bigger than usual.                                       |

Override `pmUtil` callback to access more settings

    {
        version: 170825,
        callback: {
            load: function (element) {
                /* Executed on form loaded */
                pmUtil.debug('{pmBootbox} settings.callback.load() default');

                var recursive = $(element).data('recursive') || settings.recursive;
                if (null !== recursive) {
                    $('.pm-bootbox-form-dialog').find(recursive).pmBootbox(settings);
                }
            },
            success: function () {
                /* Executed on submit success */
                pmUtil.debug('{pmBootbox} settings.callback.success() default');

                window.location.reload(true);
            },
            init: function () {
                /* Executed on init */
                pmUtil.debug('{pmBootbox} settings.callback.init() default');
            }
        },
        text: {
            save: 'Speichern',
            cancel: 'Abbrechen',
            close: 'Schließen'
        },
        use_form_action: true,
        use_pm_markdown: false,
        disable_buttons: false,
        recursive: null
    };


## pmMarkdown

### Setup

Include pmUtil and enable pmMarkdown

    <script type="text/javascript" src="{{ asset('bundles/pmtool/module/pm-util/pm-util.js') }}"></script>
    <script type="text/javascript">
        pmUtil.config.module.simpleMde.enabled = true;
        {% if app.debug %}
        pmUtil.config.debugging = true;
        {% endif %}
    </script>

Now you can define textareas as markdown editor:

    <textarea class="pm-markdown"></textarea>
