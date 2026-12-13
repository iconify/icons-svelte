<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ue6ng069b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ue6ng069b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:mikrotik-wordmark" {...props}></Icon>
