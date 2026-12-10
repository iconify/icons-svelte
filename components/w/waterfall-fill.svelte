<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f3uwrz6uf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="f3uwrz6uf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:waterfall-fill" {...props}></Icon>
