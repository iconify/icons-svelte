<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ot2agbosk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ot2agbosk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:send-up-right" {...props}></Icon>
