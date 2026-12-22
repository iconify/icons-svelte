<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/acczxgbzk.css';
import '../../css/x/xl-s5zbbt.css';
import '../../css/r/rrcr4qbsm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="acczxgbzk"/><path class="xl-s5zbbt"/><path class="rrcr4qbsm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:rook-wordmark" {...props}></Icon>
