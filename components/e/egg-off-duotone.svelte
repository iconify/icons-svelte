<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h33w9el3i.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/x/x7s188mjf.css';
import '../../css/h/h5q3esjkj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h33w9el3i"/><path class="sxs-rfblv"/><path class="x7s188mjf"/><path class="h5q3esjkj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:egg-off-duotone" {...props}></Icon>
