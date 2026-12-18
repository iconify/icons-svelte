<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xcb7lyagm.css';
import '../../css/y/y-8vchkvu.css';
import '../../css/g/gggs9db-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xcb7lyagm"/><line x1="12" x2="12" y1="13.5" y2="15.5"/><rect class="y-8vchkvu"/><path class="gggs9db-d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:carrier-pigeon" {...props}></Icon>
