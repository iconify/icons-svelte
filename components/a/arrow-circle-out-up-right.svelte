<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/axy_l0bnd.css';
import '../../css/s/s3ky5ibnb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="axy_l0bnd"/><line x1="10.5" x2="20" y1="13.5" y2="4"/><path class="s3ky5ibnb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-circle-out-up-right" {...props}></Icon>
