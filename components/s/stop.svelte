<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/keku1hb-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="keku1hb-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:stop" {...props}></Icon>
