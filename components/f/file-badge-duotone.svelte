<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/noorngb2n.css';
import '../../css/d/dq31nxbko.css';
import '../../css/i/ie1i99bwi.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/j/jvo6nabch.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="noorngb2n"/><path class="dq31nxbko"/><path class="ie1i99bwi"/><path class="boz1ay-3b"/><path class="jvo6nabch"/><path class="dq31nxbko"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-badge-duotone" {...props}></Icon>
