<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bry9-jg7a.css';
import '../../css/s/st5t-webl.css';
import '../../css/a/a0_vv71ul.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bry9-jg7a"/><path class="st5t-webl wm-a"/><path class="a0_vv71ul"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:black-cat-duo" {...props}></Icon>
