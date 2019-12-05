In some cases you might want make use of aggregated helpline information.  In order use the setting:

`static tomato_helpline_routing = true;`

When a call comes in first a lookup will occur in Tomato to determine which root server can handle that request.  If the root server matches first `helpline_bmlt_root_server` if used, and then `bmlt_root_server`, it will use that for the subsequent routing requests.  Otherwise it will use the helpline routing field for the remote root servers in the tomato response.



