<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b45regz4b.css';
import '../../css/c/cco1srbaw.css';
import '../../css/o/oz1vzfbwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b45regz4b"/><circle class="cco1srbaw"/><path class="oz1vzfbwv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:avatar-dino" {...props}></Icon>
