<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j96_6vbqv.css';
import '../../css/j/jhgk0ib4y.css';
import '../../css/j/jijhcl4bm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j96_6vbqv"/><circle class="jhgk0ib4y"/><path class="jijhcl4bm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:geofence" {...props}></Icon>
