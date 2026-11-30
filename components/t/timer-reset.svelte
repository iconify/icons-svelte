<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k6c3mtgma.css';
import '../../css/r/rbxzdccul.css';
import '../../css/c/cn7uazbij.css';
import '../../css/h/hh02tz73t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="k6c3mtgma"/><path class="rbxzdccul"/><path class="cn7uazbij"/><path class="hh02tz73t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:timer-reset" {...props}></Icon>
