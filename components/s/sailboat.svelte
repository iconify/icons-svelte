<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f7srs8bvs.css';
import '../../css/t/tze-y1zbo.css';
import '../../css/r/r8gxl2e2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f7srs8bvs"/><path class="tze-y1zbo"/><path class="r8gxl2e2z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sailboat" {...props}></Icon>
