<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d4b28p-zy.css';
import '../../css/r/r-vpihwjv.css';
import '../../css/b/b_y6u2zee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d4b28p-zy wm-k"/><path class="r-vpihwjv"/><circle class="b_y6u2zee wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:plum-blossom" {...props}></Icon>
