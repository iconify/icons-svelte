<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pwcx8ro2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="pwcx8ro2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:waterfall-bold" {...props}></Icon>
