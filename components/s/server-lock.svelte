<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k7q5m9b4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k7q5m9b4j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-lock" {...props}></Icon>
