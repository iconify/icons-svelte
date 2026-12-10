<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hye2-pcpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="hye2-pcpg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:xylophone" {...props}></Icon>
