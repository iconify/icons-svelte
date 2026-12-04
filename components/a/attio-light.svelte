<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e18-ygqji.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":69,"height":56};
const content = `<path class="e18-ygqji"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:attio-light" {...props}></Icon>
