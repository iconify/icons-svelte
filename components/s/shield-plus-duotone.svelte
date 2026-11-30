<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/ezzhmbj5r.css';
import '../../css/x/x1_r36phd.css';
import '../../css/l/l517yxbln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ezzhmbj5r"/><path class="ezzhmbj5r"/><path class="x1_r36phd"/><path class="l517yxbln"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shield-plus-duotone" {...props}></Icon>
