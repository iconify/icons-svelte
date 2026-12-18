<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qcv7hfbbv.css';
import '../../css/g/gfj49mb1y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qcv7hfbbv"/><line x1="8.5" x2="8.5" y1="5" y2="19"/><path class="gfj49mb1y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:text-input-alert" {...props}></Icon>
