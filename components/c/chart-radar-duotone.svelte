<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/udjlv6j6k.css';
import '../../css/a/azj37obeu.css';
import '../../css/a/a9y-o92yv.css';
import '../../css/t/tx4x8nmws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="udjlv6j6k"/><path class="azj37obeu"/><path class="udjlv6j6k"/><path class="a9y-o92yv"/><path class="tx4x8nmws"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-radar-duotone" {...props}></Icon>
