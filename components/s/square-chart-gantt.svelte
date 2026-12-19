<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g6cvde06a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g6cvde06a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chart-gantt" {...props}></Icon>
