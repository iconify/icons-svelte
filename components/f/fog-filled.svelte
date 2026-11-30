<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bcq2mt3-h.css';
import '../../css/a/a523h9bda.css';
import '../../css/s/sx73qmyuv.css';
import '../../css/k/ksfo9yk6c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bcq2mt3-h"/><path class="a523h9bda"/><path class="sx73qmyuv"/><path class="ksfo9yk6c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fog-filled" {...props}></Icon>
