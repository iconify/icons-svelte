<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wngvvab7v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="wngvvab7v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-clock-light" {...props}></Icon>
