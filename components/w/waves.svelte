<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pu_3dqbwq.css';
import '../../css/z/z_-ss7bdv.css';
import '../../css/f/futrzuzcu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pu_3dqbwq"/><path class="z_-ss7bdv"/><path class="futrzuzcu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:waves" {...props}></Icon>
