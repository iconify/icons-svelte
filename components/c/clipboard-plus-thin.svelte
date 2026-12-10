<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wnbtjs8_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="wnbtjs8_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clipboard-plus-thin" {...props}></Icon>
