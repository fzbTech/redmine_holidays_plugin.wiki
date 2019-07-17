Welcome to the redmine_holidays_plugin wiki!
Redmine 3.4.11 error code
`ActionView::Template::Error (undefined method `holiday?' for Mon, 15 Jul 2019:Date):
     8: <% day = calendar.startdt
     9: while day <= calendar.enddt %>
    10: <%= ("<td class='week-number' title='#{ l(:label_week) }'>#{(day+(11-day.cwday)%7).cweek}</td>".html_safe) if day.cwday == calendar.first_wday %>
    11: <td class="<%= day.month==calendar.month ? 'even' : 'odd' %><%= ' today' if Date.today == day %><%= ' holiday' if day.holiday?(Setting.plugin_redmine_holidays_plugin['region']) || day.wday == 0 || day.wday == 6 %>">
    12: <p class="day-num">
    13:   <% if day.holiday?(Setting.plugin_redmine_holidays_plugin['region']) %><span style="float:left; padding: 1px;"><%= day.holidays(Setting.plugin_redmine_holidays_plugin['region']).first[:name] %></span><% end %>
    14:   <%= day.day %>
  plugins/redmine_holidays_plugin/app/views/common/_calendar.html.erb:11:in `_plugins_redmine_holidays_plugin_app_views_common__calendar_html_erb__2311437966732476203_70132541833220'
  app/views/my/blocks/_calendar.html.erb:3:in `_app_views_my_blocks__calendar_html_erb__1880194794999384987_70132541994640'
  app/helpers/my_helper.rb:87:in `render_calendar_block'
  app/helpers/my_helper.rb:64:in `render_block_content'
  app/helpers/my_helper.rb:35:in `render_block'
  app/helpers/my_helper.rb:27:in `block in render_blocks'
  app/helpers/my_helper.rb:26:in `each'
  app/helpers/my_helper.rb:26:in `render_blocks'
  app/views/my/page.html.erb:13:in `block in _app_views_my_page_html_erb__4284056236263613480_70132529892840'
  app/views/my/page.html.erb:11:in `each'
  app/views/my/page.html.erb:11:in `_app_views_my_page_html_erb__4284056236263613480_70132529892840'
  lib/redmine/sudo_mode.rb:63:in `sudo_mode'
`