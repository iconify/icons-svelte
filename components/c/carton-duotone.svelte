<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ug6l5hbun.css';
import '../../css/h/hfe-57rvs.css';
import '../../css/r/riix_db4t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ug6l5hbun"/><path class="hfe-57rvs"/><path class="riix_db4t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:carton-duotone" {...props}></Icon>
