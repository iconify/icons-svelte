<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eh8tuubjo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="eh8tuubjo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:zeromq-wordmark" {...props}></Icon>
