<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dyktd2-kb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="dyktd2-kb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:bell-plus-thin" {...props}></Icon>
