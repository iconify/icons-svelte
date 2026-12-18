<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5i-887ng.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5i-887ng"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:pie-chart-3" {...props}></Icon>
