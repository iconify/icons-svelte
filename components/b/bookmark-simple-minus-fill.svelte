<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mhw0vlbsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="mhw0vlbsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:bookmark-simple-minus-fill" {...props}></Icon>
