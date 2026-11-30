<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yxbf8bcul.css';
import '../../css/a/art4w1h5l.css';
import '../../css/v/vrt0snbay.css';
import '../../css/e/erl66-z4k.css';
import '../../css/h/hjnbe2b-e.css';
import '../../css/j/jk1flcb-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yxbf8bcul"/><path class="art4w1h5l"/><path class="vrt0snbay"/><path class="erl66-z4k"/><path class="hjnbe2b-e"/><path class="jk1flcb-m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-no-axes-column-duotone" {...props}></Icon>
