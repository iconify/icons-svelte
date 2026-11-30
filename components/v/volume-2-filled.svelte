<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wni9b1baj.css';
import '../../css/o/o_7eafbef.css';
import '../../css/n/n-89eby9a.css';
import '../../css/a/acixghbyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wni9b1baj"/><path class="o_7eafbef"/><path class="n-89eby9a"/><path class="acixghbyt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:volume-2-filled" {...props}></Icon>
