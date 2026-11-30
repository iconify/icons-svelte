<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/ba87ghuow.css';
import '../../css/f/fzqbn6bam.css';
import '../../css/j/jgivm2ram.css';
import '../../css/h/hxor6ub5e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ba87ghuow"/><path class="fzqbn6bam"/><path class="jgivm2ram"/><path class="hxor6ub5e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:x-duotone" {...props}></Icon>
