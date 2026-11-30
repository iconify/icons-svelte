<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hokitthxg.css';
import '../../css/u/uvr7w96sn.css';
import '../../css/s/saycj3wxh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hokitthxg"/><path class="uvr7w96sn"/><path class="saycj3wxh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:origami" {...props}></Icon>
