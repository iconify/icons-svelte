<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/ssp7_rbfd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ssp7_rbfd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:waterfall-light" {...props}></Icon>
