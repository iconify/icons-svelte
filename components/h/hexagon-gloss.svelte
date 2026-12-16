<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ytetl8sfs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k ytetl8sfs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hexagon-gloss" {...props}></Icon>
