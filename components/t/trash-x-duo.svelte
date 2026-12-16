<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qi9j3qbbt.css';
import '../../css/v/vo6utbmks.css';
import '../../css/f/fnqqe5b5e.css';
import '../../css/o/oavb46-pc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qi9j3qbbt"/><path class="vo6utbmks wm-s"/><path class="fnqqe5b5e"/><path class="oavb46-pc wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:trash-x-duo" {...props}></Icon>
