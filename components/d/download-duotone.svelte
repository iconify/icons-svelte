<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jhvravyyw.css';
import '../../css/c/cowmgibza.css';
import '../../css/k/ki3biobba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jhvravyyw"/><path class="cowmgibza"/><path class="ki3biobba"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:download-duotone" {...props}></Icon>
