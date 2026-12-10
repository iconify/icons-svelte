<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gm5g63bwi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gm5g63bwi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:flag-slash-thin" {...props}></Icon>
