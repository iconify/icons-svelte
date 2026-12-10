<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yl-2veb_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="yl-2veb_n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-magnifying-glass-fill" {...props}></Icon>
