<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hhhm4os_k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="hhhm4os_k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:envelope-plus-thin" {...props}></Icon>
