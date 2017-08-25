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
