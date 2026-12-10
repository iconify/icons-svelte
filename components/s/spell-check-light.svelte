<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fpo25zbyn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="fpo25zbyn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:spell-check-light" {...props}></Icon>
