<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p3df7_hdi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p3df7_hdi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-up-outline" {...props}></Icon>
