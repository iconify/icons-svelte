<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vic_3jhng.css';
import '../../css/y/yhk2imusu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vic_3jhng"/><line x1="14" x2="12.75" y1="13.5" y2="8.75"/><line x1="11.25" x2="14" y1="8.75" y2="8.75"/><path class="yhk2imusu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:personal-watercraft" {...props}></Icon>
