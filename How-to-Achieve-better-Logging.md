While dealing with distributed system you need TraceId to traceback your logs(By splunk let's say).

For which Spring has given a powerful tool - Spring Cloud Sleuth .

How to Use-

* add this dependency to your project :- 
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-sleuth</artifactId>
    </dependency>
* add this to application property

    logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss.SSS} %5p --- [%t] %-40.40logger{39} : [traceId -%X{TraceId:-}] %m%n

* In the Above TraceId is taken from MDC(Mapped Diagnostic Context) which is given by Slf4j . MDC in Log4j allows us to fill a map-like structure with pieces of information that are accessible through outthe application .

You can set the value of TraceId using MDC.put("TraceId","<UUID>") and access the value using MDC.get("TraceId") . You can set the value of Trace Id on each endpoint call using OncePer RequestFilter


    @Component
    @Order(value = 1)
    @Slf4j
    public class TransactionFilter extends OncePerRequestFilter {

    public static final String TRACE_ID = "TraceId";

    @Override
    protected void doFilterInternal(
        HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {
        try {

        if (request.getHeader(TRACE_ID) != null && request.getHeader(TRACE_ID).length() > 0) {
            MDC.put(TRACE_ID, request.getHeader(TRACE_ID));
        } else {
            MDC.put(TRACE_ID, UUID.randomUUID().toString());
        }

        } catch (Exception ex) {
        ex.printStackTrace();
        }

        filterChain.doFilter(request, response);
    }
    }

