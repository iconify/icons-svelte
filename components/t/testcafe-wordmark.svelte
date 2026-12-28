<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q8f8-6l3z.css';
import '../../css/m/m35s4eact.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="q8f8-6l3z"/><path class="m35s4eact"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:testcafe-wordmark" {...props}></Icon>
