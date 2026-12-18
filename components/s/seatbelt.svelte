<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dilyx4bal.css';
import '../../css/b/bevy7fbpf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="dilyx4bal"/><path class="bevy7fbpf"/><line x1="8.5" x2="16.5" y1="11" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:seatbelt" {...props}></Icon>
