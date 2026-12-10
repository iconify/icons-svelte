<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gvo4enbgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gvo4enbgh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:coffee-cup-takeaway-thin" {...props}></Icon>
