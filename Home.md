New session:

- github.com/jfyne/live/http.go
- calls `func (h *HttpEngine) serveWS(ctx context.Context, w http.ResponseWriter, r *http.Request)`
- calls `func (h *HttpEngine) _serveWS(ctx context.Context, r *http.Request, session Session, c *websocket.Conn)`
- calls `func (e *BaseEngine) CallEvent(ctx context.Context, t string, sock Socket, msg Event) error`
- `    handler, err := e.handler.getEvent(t)…`
- `    data, err := handler(ctx, sock, params)`
