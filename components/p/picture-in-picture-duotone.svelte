<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/eg58kcn8b.css';
import '../../css/h/h05vz1bgi.css';
import '../../css/j/jq-brsbev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="eg58kcn8b"/><path class="h05vz1bgi"/><path class="jq-brsbev"/><path class="h05vz1bgi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:picture-in-picture-duotone" {...props}></Icon>
