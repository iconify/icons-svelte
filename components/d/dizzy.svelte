<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/c/cql1pwtbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><line x1="7.5" x2="10.5" y1="8" y2="11"/><line x1="10.5" x2="7.5" y1="8" y2="11"/><line x1="13.5" x2="16.5" y1="8" y2="11"/><line x1="16.5" x2="13.5" y1="8" y2="11"/><circle class="cql1pwtbp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dizzy" {...props}></Icon>
