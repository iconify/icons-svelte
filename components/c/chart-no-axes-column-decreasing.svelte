<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jlzugdsit.css';
import '../../css/n/nyr8osnsm.css';
import '../../css/v/vtk-4lbic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jlzugdsit"/><path class="nyr8osnsm"/><path class="vtk-4lbic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-no-axes-column-decreasing" {...props}></Icon>
