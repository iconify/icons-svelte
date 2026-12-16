<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lcc7hcbtj.css';
import '../../css/a/a9buk_fge.css';
import '../../css/u/uldj1revw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lcc7hcbtj wm-k"/><path class="a9buk_fge wm-a"/><path class="uldj1revw wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:crutch" {...props}></Icon>
