<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q0g36o44w.css';
import '../../css/s/sdtq7qbwh.css';
import '../../css/t/tccuefbvc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q0g36o44w"/><path class="sdtq7qbwh"/><path class="tccuefbvc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:stethoscope-duo-stroke" {...props}></Icon>
