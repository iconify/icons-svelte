<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n1ttcrb1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="n1ttcrb1i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-clock-bold" {...props}></Icon>
