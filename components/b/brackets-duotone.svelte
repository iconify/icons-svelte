<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fneoiub9s.css';
import '../../css/r/r1r7slyge.css';
import '../../css/t/tguqotcqi.css';
import '../../css/y/yiaroubit.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fneoiub9s"/><path class="r1r7slyge"/><path class="tguqotcqi"/><path class="yiaroubit"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:brackets-duotone" {...props}></Icon>
