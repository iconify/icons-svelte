<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/czrmo5bbe.css';
import '../../css/m/mbypo5bdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="czrmo5bbe"/><path class="mbypo5bdf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:twitch-contrast" {...props}></Icon>
