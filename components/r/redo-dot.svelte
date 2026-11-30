<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o5bhkgbjf.css';
import '../../css/p/pizivf--y.css';
import '../../css/a/a40-q4jhw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o5bhkgbjf"/><path class="pizivf--y"/><path class="a40-q4jhw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:redo-dot" {...props}></Icon>
