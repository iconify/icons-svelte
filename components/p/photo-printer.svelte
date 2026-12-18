<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wq7pembvu.css';
import '../../css/d/dxwut5yxq.css';
import '../../css/j/j9bum1bsb.css';
import '../../css/m/mfel_sbub.css';
import '../../css/r/r5dcy0bgb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wq7pembvu"/><circle class="dxwut5yxq"/><path class="j9bum1bsb"/><path class="mfel_sbub"/><circle class="r5dcy0bgb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:photo-printer" {...props}></Icon>
