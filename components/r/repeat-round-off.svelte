<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/az6s7zknw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="az6s7zknw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:repeat-round-off" {...props}></Icon>
