<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ixxu86-be.css';
import '../../css/b/bey2lo5-m.css';
import '../../css/d/ddgksjbyn.css';
import '../../css/r/rt171ku5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ixxu86-be"/><path class="bey2lo5-m"/><path class="ddgksjbyn"/><path class="rt171ku5o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shape-exclude-duotone" {...props}></Icon>
