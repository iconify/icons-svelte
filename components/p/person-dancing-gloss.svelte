<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nxlk8bmfc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nxlk8bmfc wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-dancing-gloss" {...props}></Icon>
