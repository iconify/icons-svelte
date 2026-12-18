<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/syqr7ejme.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="syqr7ejme"/><line x1="16.5" x2="16.5" y1="13.5" y2="20.5"/><line x1="15.5" x2="15.5" y1="6.5" y2="13.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:towel" {...props}></Icon>
