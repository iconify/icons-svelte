<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e04vjobzb.css';
import '../../css/q/qo5lp0rsu.css';
import '../../css/w/wj400431b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="e04vjobzb"/><rect class="qo5lp0rsu"/><line x1="6.5" x2="8.5" y1="7" y2="7"/><line x1="6.5" x2="8.5" y1="17" y2="17"/><line x1="18.5" x2="18.5" y1="4" y2="20"/><path class="wj400431b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:autoscale" {...props}></Icon>
