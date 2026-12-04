<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n9advcbul.css';
import '../../css/e/ehwd2nlol.css';
import '../../css/l/l5mfd2bpp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="n9advcbul"/><path class="ehwd2nlol"/><path class="l5mfd2bpp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:livekit" {...props}></Icon>
