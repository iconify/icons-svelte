<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p8f52r7fz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="p8f52r7fz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-pencil" {...props}></Icon>
