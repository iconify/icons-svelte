<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/erl66-z4k.css';
import '../../css/n/nyr8osnsm.css';
import '../../css/u/ulbqidbmj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="erl66-z4k"/><path class="nyr8osnsm"/><path class="ulbqidbmj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-no-axes-column-increasing" {...props}></Icon>
