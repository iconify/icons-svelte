<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t3dce1b6r.css';
import '../../css/h/h-_h5gbjg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="t3dce1b6r"/><path class="h-_h5gbjg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tv-tender" {...props}></Icon>
