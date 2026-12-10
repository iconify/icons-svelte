<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/opa8w6h1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="opa8w6h1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:regex-bold" {...props}></Icon>
