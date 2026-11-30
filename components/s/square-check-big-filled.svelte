<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/l/lolxq32rt.css';
import '../../css/s/s55olbcqz.css';
import '../../css/x/x_dwqwivu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGi9rRbd7S" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="lolxq32rt"/></mask><g mask="url(#SVGi9rRbd7S)"><path class="s55olbcqz"/></g><path class="x_dwqwivu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-check-big-filled" {...props}></Icon>
