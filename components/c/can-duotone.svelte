<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e96rkmbdh.css';
import '../../css/p/p645q68my.css';
import '../../css/a/avl7mkssj.css';
import '../../css/m/m-ykjcb4b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e96rkmbdh"/><path class="p645q68my"/><path class="e96rkmbdh"/><path class="p645q68my"/><path class="avl7mkssj"/><path class="m-ykjcb4b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:can-duotone" {...props}></Icon>
