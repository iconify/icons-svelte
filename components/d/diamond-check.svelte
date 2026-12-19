<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qdm-t9qog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qdm-t9qog"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-check" {...props}></Icon>
