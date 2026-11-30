<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xly85_bbb.css';
import '../../css/x/xm7r9_b9y.css';
import '../../css/b/beu8enohc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xly85_bbb"/><path class="xm7r9_b9y"/><path class="xly85_bbb"/><path class="beu8enohc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vote-duotone" {...props}></Icon>
