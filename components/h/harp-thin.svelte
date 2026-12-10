<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o20f8ybxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="o20f8ybxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:harp-thin" {...props}></Icon>
