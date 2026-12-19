<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w-jzracjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w-jzracjr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:squares-overlap-diagonal-3" {...props}></Icon>
