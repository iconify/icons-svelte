<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mvjf2ebxj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mvjf2ebxj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:appsignal-logo" {...props}></Icon>
