<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zdwe2kb1f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zdwe2kb1f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:router-modem-2" {...props}></Icon>
