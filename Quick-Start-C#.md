``private JsonCallback m_callback;``
        ``[DllImport("AiHttpHook.dll", CharSet = CharSet.Ansi)]``
        ``static extern int StartPageHook(IntPtr _dwNewLong);``
        ``private delegate int JsonCallback(string _file, string _json, string _send, string _host);``

        ``public void Init()``
        ``{``
            ``m_callback = new JsonCallback(JsonProc);``
            ``StartPageHook(Marshal.GetFunctionPointerForDelegate(m_callback));``
        ``}``

        ``private int JsonProc(string _file, string _json, string _send, string _host)``
        ``{``
            ``//处理``
            ``return 0;``