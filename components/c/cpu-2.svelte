<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ns619h_ns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ns619h_ns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cpu-2" {...props}></Icon>
