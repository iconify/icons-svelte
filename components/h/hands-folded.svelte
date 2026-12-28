<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gt05aqb4g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gt05aqb4g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:hands-folded" {...props}></Icon>
