<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f3pu3wmmk.css';
import '../../css/v/v4t3l6h1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="f3pu3wmmk"/><path clip-rule="evenodd" class="v4t3l6h1j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:ui-panel-left-collapse-16" {...props}></Icon>
