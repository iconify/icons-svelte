<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f9h3k1hvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="f9h3k1hvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-clock-bold" {...props}></Icon>
