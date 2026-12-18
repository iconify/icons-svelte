<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/oc14sgbzs.css';
import '../../css/p/pcfaad8it.css';
import '../../css/k/kfedxnhwx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="8" x2="8" y1="15.5" y2="3.5"/><path class="oc14sgbzs"/><line x1="8" x2="20.5" y1="15.5" y2="15.5"/><path class="pcfaad8it"/><line x1="8" x2="3.5" y1="15.5" y2="20"/><path class="kfedxnhwx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:axis-3d" {...props}></Icon>
