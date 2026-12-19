<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c1gmvpbxq.css';
import '../../css/e/ebb6o3aez.css';
import '../../css/s/sv4y53rze.css';
import '../../css/i/i7nj5vc9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c1gmvpbxq"/><path class="ebb6o3aez"/><path class="sv4y53rze"/><path class="i7nj5vc9j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-bulk" {...props}></Icon>
