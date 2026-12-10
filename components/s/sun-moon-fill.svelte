<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ybp422bhj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ybp422bhj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:sun-moon-fill" {...props}></Icon>
