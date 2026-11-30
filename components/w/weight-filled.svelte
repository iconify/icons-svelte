<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uqjb9u2gl.css';
import '../../css/c/cg23_2b5x.css';
import '../../css/m/ms4oahbda.css';
import '../../css/w/weqndxbwb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uqjb9u2gl"/><path class="cg23_2b5x"/><path class="ms4oahbda"/><path class="weqndxbwb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:weight-filled" {...props}></Icon>
