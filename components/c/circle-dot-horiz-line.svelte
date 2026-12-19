<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qrrc88b-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qrrc88b-l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dot-horiz-line" {...props}></Icon>
