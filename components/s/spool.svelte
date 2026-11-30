<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ug6f3ibsj.css';
import '../../css/m/m7axm89-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ug6f3ibsj"/><path class="m7axm89-t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:spool" {...props}></Icon>
