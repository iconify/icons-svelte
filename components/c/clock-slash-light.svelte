<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ench7wb9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ench7wb9p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-slash-light" {...props}></Icon>
