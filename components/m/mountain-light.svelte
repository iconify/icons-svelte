<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qqv2xvb_c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="qqv2xvb_c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:mountain-light" {...props}></Icon>
