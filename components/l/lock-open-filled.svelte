<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/i4jakw2uu.css';
import '../../css/t/t-h7q1a6t.css';
import '../../css/l/lefkcbb2w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="i4jakw2uu"/><path class="t-h7q1a6t"/><path class="lefkcbb2w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lock-open-filled" {...props}></Icon>
