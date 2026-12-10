<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/emd435byt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="emd435byt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:violin" {...props}></Icon>
