<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qrn0-i1hz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qrn0-i1hz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-star" {...props}></Icon>
