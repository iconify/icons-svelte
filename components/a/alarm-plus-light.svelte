<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sons3fi-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="sons3fi-e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-plus-light" {...props}></Icon>
