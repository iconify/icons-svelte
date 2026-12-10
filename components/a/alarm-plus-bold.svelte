<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/he3g3_b3v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="he3g3_b3v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-plus-bold" {...props}></Icon>
