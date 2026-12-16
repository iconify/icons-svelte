<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n51xd45ni.css';
import '../../css/o/o-o3s5bjo.css';
import '../../css/z/zf259la7w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n51xd45ni wm-k"/><path class="o-o3s5bjo wm-k"/><path class="wm-a zf259la7w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:pear" {...props}></Icon>
