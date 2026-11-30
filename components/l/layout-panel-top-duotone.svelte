<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tdsdo0bzn.css';
import '../../css/p/p3-ghccff.css';
import '../../css/z/zll8bccxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tdsdo0bzn"/><path class="p3-ghccff"/><path class="zll8bccxy"/><path class="tdsdo0bzn"/><path class="p3-ghccff"/><path class="zll8bccxy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:layout-panel-top-duotone" {...props}></Icon>
