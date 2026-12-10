<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vw5bdmbbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="vw5bdmbbv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-pin" {...props}></Icon>
