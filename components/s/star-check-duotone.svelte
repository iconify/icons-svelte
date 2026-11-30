<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w9gj5bciq.css';
import '../../css/z/ze6sqvb6e.css';
import '../../css/j/jbj4_26xp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w9gj5bciq"/><path class="ze6sqvb6e"/><path class="jbj4_26xp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:star-check-duotone" {...props}></Icon>
