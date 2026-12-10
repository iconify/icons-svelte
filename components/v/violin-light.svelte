<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b08s27bdt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="b08s27bdt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:violin-light" {...props}></Icon>
