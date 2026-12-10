<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ffgw52bhj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ffgw52bhj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-europe" {...props}></Icon>
