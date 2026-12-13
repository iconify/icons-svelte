<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b435hcbjt.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b8wsn_bym.css';
import '../../css/v/voxmqdtla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b435hcbjt secondary"/><g class="dt0cm9dhy primary"><path class="b8wsn_bym"/><path class="voxmqdtla"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:grok-duo" {...props}></Icon>
