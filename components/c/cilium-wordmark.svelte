<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vv6wqsf-v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="vv6wqsf-v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:cilium-wordmark" {...props}></Icon>
