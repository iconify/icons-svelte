<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jjom58bni.css';
import '../../css/l/liggaibee.css';
import '../../css/c/cya2h9bxi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jjom58bni"/><path class="liggaibee"/><path class="cya2h9bxi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bell-plain-filled" {...props}></Icon>
