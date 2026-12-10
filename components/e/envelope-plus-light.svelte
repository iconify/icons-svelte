<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eeksq5bvl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="eeksq5bvl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:envelope-plus-light" {...props}></Icon>
