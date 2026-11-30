<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vcc7yrgyx.css';
import '../../css/s/sm-3l3bqg.css';
import '../../css/h/heyksv45q.css';
import '../../css/f/fpdeugbvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vcc7yrgyx"/><path class="sm-3l3bqg"/><path class="heyksv45q"/><path class="fpdeugbvx"/><path class="sm-3l3bqg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mouse-right-duotone" {...props}></Icon>
