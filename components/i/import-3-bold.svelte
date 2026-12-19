<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/atgo7wbsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="atgo7wbsc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:import-3-bold" {...props}></Icon>
