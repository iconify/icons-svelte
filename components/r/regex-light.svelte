<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nq0msyc1z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="nq0msyc1z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:regex-light" {...props}></Icon>
