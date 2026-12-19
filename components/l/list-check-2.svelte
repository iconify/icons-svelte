<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qcqhjdeaq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qcqhjdeaq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:list-check-2" {...props}></Icon>
