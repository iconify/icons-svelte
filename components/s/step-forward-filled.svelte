<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jgff3nlzg.css';
import '../../css/r/r-btnzl1s.css';
import '../../css/a/a4oza3fug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jgff3nlzg"/><path class="r-btnzl1s"/><path class="a4oza3fug"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:step-forward-filled" {...props}></Icon>
