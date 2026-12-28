<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w6-o_eqpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="w6-o_eqpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:phone-right-beside-paper-outline-with-justified-text" {...props}></Icon>
