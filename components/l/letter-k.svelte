<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fnd7xmjvk.css';
import '../../css/i/i4qhi8b3h.css';
import '../../css/w/wo23ajbmh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fnd7xmjvk"/><path class="i4qhi8b3h"/><path class="wo23ajbmh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-k" {...props}></Icon>
