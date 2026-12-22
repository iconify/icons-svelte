<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ehyb29bua.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ehyb29bua"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:crio-wordmark" {...props}></Icon>
