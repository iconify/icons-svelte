<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hs6vwdbqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="hs6vwdbqg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:coffee-bean" {...props}></Icon>
