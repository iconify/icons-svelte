<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p4x0fxg-e.css';
import '../../css/v/v4m1sab5m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="p4x0fxg-e"/><path class="v4m1sab5m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:unison-wordmark" {...props}></Icon>
