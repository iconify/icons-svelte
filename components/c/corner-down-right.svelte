<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p4ew0z-2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p4ew0z-2g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-down-right" {...props}></Icon>
