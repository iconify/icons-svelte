<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/maij0ac9p.css';
import '../../css/d/d51oq3brf.css';
import '../../css/s/spxfuabui.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="maij0ac9p wm-k"/><path class="d51oq3brf wm-a"/><circle class="spxfuabui wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:marigold" {...props}></Icon>
