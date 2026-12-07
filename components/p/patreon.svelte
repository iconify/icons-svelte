<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v6f3_b5_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v6f3_b5_m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="reicon:patreon" {...props}></Icon>
