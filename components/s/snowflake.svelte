<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sq-2nfb9s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="sq-2nfb9s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:snowflake" {...props}></Icon>
