<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dcp0xab8d.css';
import '../../css/v/v9mlycchp.css';
import '../../css/w/w732_213z.css';
import '../../css/t/tvuvbxsxk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dcp0xab8d"/><path class="v9mlycchp"/><path class="w732_213z"/><path class="tvuvbxsxk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:podium-duotone" {...props}></Icon>
