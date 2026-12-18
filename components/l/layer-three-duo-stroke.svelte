<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h11vsuspo.css';
import '../../css/r/rdbyxwbov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h11vsuspo"/><path class="rdbyxwbov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-three-duo-stroke" {...props}></Icon>
