<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d7wrkytyw.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vg7no3btu.css';
import '../../css/a/avoadbc2z.css';
import '../../css/d/dsojh_b0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d7wrkytyw secondary"/><g class="dt0cm9dhy primary"><path class="vg7no3btu"/><path class="avoadbc2z"/><path class="dsojh_b0n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:notion-duo" {...props}></Icon>
