<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bptpbdbdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="bptpbdbdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:spouted-oil-lamp-with-smoke-curl" {...props}></Icon>
