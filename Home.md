# Demonstration of issues with Primefaces p:dataTable vs JSF Mojarra 2.3.x (and issue with useBundledJsf since JSF Mojarra 2.8.11)

This mini test web app demonstrates:

- Issue#1: An issue with a basic editable Primefaces p:dataTable vs JSF Mojarra 2.3.x reported as [JAVASERVERFACES-4183
Mojarra 2.3.0-m06: Glassfish4.1.1: Primefaces 6.0: basic p:dataTable with rowEdit fails](https://java.net/jira/browse/JAVASERVERFACES-4183)

- Issue#2: An issue with useBundledJsf in glassfish-web.xml. Reported as: [JAVASERVERFACES-4182 useBundledJsf does not work completely: causes Target Unreachable, identifier … resolved to null](https://java.net/jira/browse/JAVASERVERFACES-4182)

Currently for:

- NetBeans 8.1
- Glassfish 4.1.1
- Primefaces 6.0 (included under ./lib)
- Mojarra: javax.faces-2.3.0-m06.jar (included under ./lib)

The project also includes under ./lib for convenience these Mojarra versions: javax.faces-2.2.8-12.jar, javax.faces-2.2.8-17.jar, javax.faces-2.2.8-18.jar

**IMPORTANT: because of Issue#2 (the useBundledJsf problem) in order to investigate Issue#1 (the p:dataTable problem) completely, you can't simply switch between application-specific javax.faces.jar versions using the NetBeans library jar chooser in the project. TO COMPARE USING DIFFERENT JSF MOJARRA VERSIONS YOU MUST THEREFORE COPY THE DESIRED javax.faces.jar VERSION OVER .../glassfish/modules/javax.faces.jar (with Glassfish stopped, and then - to be sure - clear the Glassfish caches before restarting each time).**

For example, the Issue#1 p:dataTable problem does not occur with any of the javax.faces-2.2.8-x.jar versions, so to show it is a problem with javax.faces-2.3.0-m06.jar, copy that jar over .../glassfish/modules/javax.faces.jar.


***


### To demonstrate the Issue#1 row-editable p:dataTable problem with javax.faces-2.3.0-m06.jar

- First use the javax.faces.jar provided with NetBeans8.1/Glassfish4.1.1 (or copy one of the javax.faces-2.2.8-x.jar versions provided over .../glassfish/modules/javax.faces.jar).

- (Re)start Glassfish and run the web app from within NetBeans8.1. It will bring up an index page that echoes the Mojarra version, and offers a link to a p:dataTable test page. Click on that link, use row editing in the functioning p:dataTable.

- Undeploy the web app and stop Glassfish. Copy javax.faces-2.3.0-m06.jar over .../glassfish/modules/javax.faces.jar. Restart Glassfish (after clearing caches to be sure) and run the web app again. 

- Check that the index page echoes the Mojarra version 2.3.0-m06.

- Click on the p:dataTable to get this error:

`Severe:   Error Rendering View[/tableDEBUG.xhtml]`
`java.lang.NullPointerException`
	`at com.sun.faces.facelets.util.DevTools.writeAttributes(DevTools.java:410)`
	`at com.sun.faces.facelets.util.DevTools.writeStart(DevTools.java:463)`
	`at com.sun.faces.facelets.util.DevTools.writeComponent(DevTools.java:272)`
	`at com.sun.faces.facelets.util.DevTools.writeComponent(DevTools.java:291)`
	`at com.sun.faces.facelets.util.DevTools.writeComponent(DevTools.java:291)`
	`at com.sun.faces.facelets.util.DevTools.writeComponent(DevTools.java:291)`
	`at com.sun.faces.facelets.util.DevTools.debugHtml(DevTools.java:202)`
	`at com.sun.faces.facelets.tag.ui.UIDebug.writeDebugOutput(UIDebug.java:153)`
	`at com.sun.faces.facelets.tag.ui.UIDebug.encodeBegin(UIDebug.java:134)`
	`at javax.faces.component.UIComponent.encodeAll(UIComponent.java:1903)`
	`at javax.faces.component.UIComponent.encodeAll(UIComponent.java:1908)`
	`at javax.faces.component.UIComponent.encodeAll(UIComponent.java:1908)`
	`at com.sun.faces.application.view.FaceletViewHandlingStrategy.renderView(FaceletViewHandlingStrategy.java:460)`
	`at com.sun.faces.application.view.MultiViewHandler.renderView(MultiViewHandler.java:136)`
	`at com.sun.faces.lifecycle.RenderResponsePhase.execute(RenderResponsePhase.java:126)`
	`at com.sun.faces.lifecycle.Phase.doPhase(Phase.java:101)`
	`at com.sun.faces.lifecycle.LifecycleImpl.render(LifecycleImpl.java:223)`
	`at javax.faces.webapp.FacesServlet.service(FacesServlet.java:669)`
	`at org.apache.catalina.core.StandardWrapper.service(StandardWrapper.java:1682)`
	`at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:318)`
	`at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:160)`
	`at org.apache.catalina.core.StandardPipeline.doInvoke(StandardPipeline.java:734)`
	`at org.apache.catalina.core.StandardPipeline.invoke(StandardPipeline.java:673)`
	`at com.sun.enterprise.web.WebPipeline.invoke(WebPipeline.java:99)`
	`at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:174)`
	`at org.apache.catalina.connector.CoyoteAdapter.doService(CoyoteAdapter.java:416)`
	`at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:283)`
	`at com.sun.enterprise.v3.services.impl.ContainerMapper$HttpHandlerCallable.call(ContainerMapper.java:459)`
	`at com.sun.enterprise.v3.services.impl.ContainerMapper.service(ContainerMapper.java:167)`
	`at org.glassfish.grizzly.http.server.HttpHandler.runService(HttpHandler.java:206)`
	`at org.glassfish.grizzly.http.server.HttpHandler.doHandle(HttpHandler.java:180)`
	`at org.glassfish.grizzly.http.server.HttpServerFilter.handleRead(HttpServerFilter.java:235)`
	`at org.glassfish.grizzly.filterchain.ExecutorResolver.execute(ExecutorResolver.java:119)`
	`at org.glassfish.grizzly.filterchain.DefaultFilterChain.executeFilter(DefaultFilterChain.java:283)`
	`at org.glassfish.grizzly.filterchain.DefaultFilterChain.executeChainPart(DefaultFilterChain.java:200)`
	`at org.glassfish.grizzly.filterchain.DefaultFilterChain.execute(DefaultFilterChain.java:132)`
	`at org.glassfish.grizzly.filterchain.DefaultFilterChain.process(DefaultFilterChain.java:111)`
	`at org.glassfish.grizzly.ProcessorExecutor.execute(ProcessorExecutor.java:77)`
	`at org.glassfish.grizzly.nio.transport.TCPNIOTransport.fireIOEvent(TCPNIOTransport.java:536)`
	`at org.glassfish.grizzly.strategies.AbstractIOStrategy.fireIOEvent(AbstractIOStrategy.java:112)`
	`at org.glassfish.grizzly.strategies.WorkerThreadIOStrategy.run0(WorkerThreadIOStrategy.java:117)`
	`at org.glassfish.grizzly.strategies.WorkerThreadIOStrategy.access00(WorkerThreadIOStrategy.java:56)`
	`at org.glassfish.grizzly.strategies.WorkerThreadIOStrategy$WorkerThreadRunnable.run(WorkerThreadIOStrategy.java:137)`
	`at org.glassfish.grizzly.threadpool.AbstractThreadPool$Worker.doWork(AbstractThreadPool.java:591)`
	`at org.glassfish.grizzly.threadpool.AbstractThreadPool$Worker.run(AbstractThreadPool.java:571)`
	`at java.lang.Thread.run(Thread.java:745)`

`Warning:   StandardWrapperValve[Faces Servlet]: Servlet.service() for servlet Faces Servlet threw exception`
`java.lang.NullPointerException`
	`at com.sun.faces.facelets.util.DevTools.writeAttributes(DevTools.java:410)`
	`at com.sun.faces.facelets.util.DevTools.writeStart(DevTools.java:463)`
	`at com.sun.faces.facelets.util.DevTools.writeComponent(DevTools.java:272)`
	`at com.sun.faces.facelets.util.DevTools.writeComponent(DevTools.java:291)`
	`at com.sun.faces.facelets.util.DevTools.writeComponent(DevTools.java:291)`
	`at com.sun.faces.facelets.util.DevTools.writeComponent(DevTools.java:291)`
	`at com.sun.faces.facelets.util.DevTools.debugHtml(DevTools.java:141)`
	`at com.sun.faces.renderkit.RenderKitUtils.renderHtmlErrorPage(RenderKitUtils.java:1299)`
	`at com.sun.faces.context.ExceptionHandlerImpl.throwIt(ExceptionHandlerImpl.java:279)`
	`at com.sun.faces.context.ExceptionHandlerImpl.handle(ExceptionHandlerImpl.java:143)`
	`at javax.faces.context.ExceptionHandlerWrapper.handle(ExceptionHandlerWrapper.java:100)`
	`at com.sun.faces.lifecycle.Phase.doPhase(Phase.java:119)`
	`at com.sun.faces.lifecycle.LifecycleImpl.render(LifecycleImpl.java:223)`
	`at javax.faces.webapp.FacesServlet.service(FacesServlet.java:669)`
	`at org.apache.catalina.core.StandardWrapper.service(StandardWrapper.java:1682)`
	`at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:318)`
	`at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:160)`
	`at org.apache.catalina.core.StandardPipeline.doInvoke(StandardPipeline.java:734)`
	`at org.apache.catalina.core.StandardPipeline.invoke(StandardPipeline.java:673)`
	`at com.sun.enterprise.web.WebPipeline.invoke(WebPipeline.java:99)`
	`at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:174)`
	`at org.apache.catalina.connector.CoyoteAdapter.doService(CoyoteAdapter.java:416)`
	`at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:283)`
	`at com.sun.enterprise.v3.services.impl.ContainerMapper$HttpHandlerCallable.call(ContainerMapper.java:459)`
	`at com.sun.enterprise.v3.services.impl.ContainerMapper.service(ContainerMapper.java:167)`
	`at org.glassfish.grizzly.http.server.HttpHandler.runService(HttpHandler.java:206)`
	`at org.glassfish.grizzly.http.server.HttpHandler.doHandle(HttpHandler.java:180)`
	`at org.glassfish.grizzly.http.server.HttpServerFilter.handleRead(HttpServerFilter.java:235)`
	`at org.glassfish.grizzly.filterchain.ExecutorResolver.execute(ExecutorResolver.java:119)`
	`at org.glassfish.grizzly.filterchain.DefaultFilterChain.executeFilter(DefaultFilterChain.java:283)`
	`at org.glassfish.grizzly.filterchain.DefaultFilterChain.executeChainPart(DefaultFilterChain.java:200)`
	`at org.glassfish.grizzly.filterchain.DefaultFilterChain.execute(DefaultFilterChain.java:132)`
	`at org.glassfish.grizzly.filterchain.DefaultFilterChain.process(DefaultFilterChain.java:111)`
	`at org.glassfish.grizzly.ProcessorExecutor.execute(ProcessorExecutor.java:77)`
	`at org.glassfish.grizzly.nio.transport.TCPNIOTransport.fireIOEvent(TCPNIOTransport.java:536)`
	`at org.glassfish.grizzly.strategies.AbstractIOStrategy.fireIOEvent(AbstractIOStrategy.java:112)`
	`at org.glassfish.grizzly.strategies.WorkerThreadIOStrategy.run0(WorkerThreadIOStrategy.java:117)`
	`at org.glassfish.grizzly.strategies.WorkerThreadIOStrategy.access00(WorkerThreadIOStrategy.java:56)`
	`at org.glassfish.grizzly.strategies.WorkerThreadIOStrategy$WorkerThreadRunnable.run(WorkerThreadIOStrategy.java:137)`
	`at org.glassfish.grizzly.threadpool.AbstractThreadPool$Worker.doWork(AbstractThreadPool.java:591)`
	`at org.glassfish.grizzly.threadpool.AbstractThreadPool$Worker.run(AbstractThreadPool.java:571)`
	`at java.lang.Thread.run(Thread.java:745)`


***

### To demonstrate the Issue#2 with useBundledJsf

A full description is given [on stackoverflow](http://stackoverflow.com/questions/39426063/glassfish4-1-1-usebundledjsf-fails-partially-causes-target-unreachable-iden).

One used to be able to easily use an application-specific JSF version by including this in glassfish-web.xml:

`<property name="useBundledJsf" value="true" />`

`<class-loader delegate="false" />`

It now (apparently since Mojarra 2.2.8-11.jar) only works partially; JSF annotations are not caught, so managed beans are not identified, resulting in this error:

`Target Unreachable, identifier 'viewBean' resolved to null`

To demonstrate the problem:

- Uncomment the 2 lines given above in glassfish-web.xml to ensure it will use an app-specific JSF.

- In NetBeans, use the Library feature to add this jar to the project: ./lib/javax.faces-2.2.8-18.jar (which is known to run the project fine when otherwise used via .../glassfish/modules/javax.faces.jar).

- Clean and build the project, then run the web app.

- From the index page follow the link to the p:dataTable test page tableDEBUG.xhtml, which uses:

    `<f:event type="preRenderView" listener="#{viewBean.reset}"/>`

The viewBean does not resolve as a managed bean, giving the error reported above. 


***







