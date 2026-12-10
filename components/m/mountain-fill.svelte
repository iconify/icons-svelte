<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fz023cbaj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="fz023cbaj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:mountain-fill" {...props}></Icon>
