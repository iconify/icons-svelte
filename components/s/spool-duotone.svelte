<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n8yso3bsn.css';
import '../../css/m/m5ysb-bjn.css';
import '../../css/u/ug6f3ibsj.css';
import '../../css/m/m7axm89-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n8yso3bsn"/><path class="m5ysb-bjn"/><path class="ug6f3ibsj"/><path class="m7axm89-t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:spool-duotone" {...props}></Icon>
