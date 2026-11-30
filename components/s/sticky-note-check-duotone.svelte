<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ymsgqcbta.css';
import '../../css/i/i9f-ksbvt.css';
import '../../css/z/zmuljubko.css';
import '../../css/q/q-frw9b4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ymsgqcbta"/><path class="i9f-ksbvt"/><path class="zmuljubko"/><path class="q-frw9b4o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sticky-note-check-duotone" {...props}></Icon>
