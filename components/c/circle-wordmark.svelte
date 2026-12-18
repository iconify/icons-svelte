<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9b_tqett.css';
import '../../css/b/btohyhbdt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="y9b_tqett"/><path class="btohyhbdt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:circle-wordmark" {...props}></Icon>
