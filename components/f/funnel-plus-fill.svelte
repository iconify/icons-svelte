<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cp9mjabmw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="cp9mjabmw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:funnel-plus-fill" {...props}></Icon>
