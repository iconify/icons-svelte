<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xwop75d2k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="xwop75d2k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:snowflake-wordmark" {...props}></Icon>
