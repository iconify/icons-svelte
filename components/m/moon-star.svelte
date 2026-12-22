<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/l/l21lvwbfw.css';
import '../../css/d/d3xucnbsl.css';
import '../../css/m/mggseab-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="l21lvwbfw"/><path class="d3xucnbsl"/><path class="mggseab-j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:moon-star" {...props}></Icon>
