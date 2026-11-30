<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jfgoaebau.css';
import '../../css/x/xe3_6cb_s.css';
import '../../css/j/j8njhabyg.css';
import '../../css/v/vr-5bobvd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jfgoaebau"/><path class="xe3_6cb_s"/><path class="j8njhabyg"/><path class="vr-5bobvd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:highlighter-duotone" {...props}></Icon>
