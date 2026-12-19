<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wp9evsl0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="wp9evsl0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:apiplatform-wordmark" {...props}></Icon>
