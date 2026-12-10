<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x5fwutb3e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="x5fwutb3e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-check-light" {...props}></Icon>
