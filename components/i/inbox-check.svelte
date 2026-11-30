<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nkw_q1bwg.css';
import '../../css/f/f2ko8hdgy.css';
import '../../css/v/vo6ezkpyw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nkw_q1bwg"/><path class="f2ko8hdgy"/><path class="vo6ezkpyw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:inbox-check" {...props}></Icon>
