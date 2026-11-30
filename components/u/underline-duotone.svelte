<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f0homrydf.css';
import '../../css/e/ej22d6s-a.css';
import '../../css/m/me3s3fbuc.css';
import '../../css/a/apw_wedhf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f0homrydf"/><path class="ej22d6s-a"/><path class="me3s3fbuc"/><path class="apw_wedhf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:underline-duotone" {...props}></Icon>
