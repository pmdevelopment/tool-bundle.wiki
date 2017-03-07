# FOSUserBundle

## Twig

Create login form with user selection:

    <div class="row">
        <div class="col-xs-6">
            {% if 'dev'==app.environment %}
                <select class="form-control form-control-solid placeholder-no-fix form-group" name="_username">
                    {% for name in "----->e.g. PMCoreUserBundle:User<-----"|fos_user_get_usernames %}
                        <option>{{ name }}</option>
                    {% endfor %}
                </select>
            {% else %}
                <input class="form-control form-control-solid placeholder-no-fix form-group" type="text" autocomplete="off" placeholder="Benutzername"
                       name="_username" required/>
            {% endif %}
    
        </div>
        <div class="col-xs-6">
            <input class="form-control form-control-solid placeholder-no-fix form-group" type="password" autocomplete="off" placeholder="Passwort" name="_password"
                   {% if 'dev' == app.environment %}value="login123" {% endif %}required/>
        </div>
    </div>

## Commands

### pm:tool:fos-user

* **password_replace** to replace all user passwords by given string
