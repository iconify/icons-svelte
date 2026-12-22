<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/t/tep2v5ble.css';
import '../../css/r/rpa0txgxl.css';
import '../../css/g/g9it8fbrj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="tep2v5ble"/><path class="rpa0txgxl"/><path class="g9it8fbrj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:image-off" {...props}></Icon>
