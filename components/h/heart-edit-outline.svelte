<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/icxgtiblu.css';
import '../../css/m/md13mmb0u.css';
import '../../css/s/syt0ru8mc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="icxgtiblu"/><path class="md13mmb0u"/><path class="syt0ru8mc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-edit-outline" {...props}></Icon>
