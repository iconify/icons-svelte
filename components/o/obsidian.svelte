<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rj_v_qeze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="rj_v_qeze"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:obsidian" {...props}></Icon>
