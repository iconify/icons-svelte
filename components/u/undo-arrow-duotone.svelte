<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m4i7gdlws.css';
import '../../css/k/kj-aqilaz.css';
import '../../css/y/ytn63gonz.css';
import '../../css/z/z6fmb5bmm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m4i7gdlws"/><path class="kj-aqilaz"/><path class="ytn63gonz"/><path class="z6fmb5bmm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:undo-arrow-duotone" {...props}></Icon>
