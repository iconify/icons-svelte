<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jhvravyyw.css';
import '../../css/p/prsg4pjvy.css';
import '../../css/k/ki3biobba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jhvravyyw"/><path class="prsg4pjvy"/><path class="ki3biobba"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:upload-duotone" {...props}></Icon>
