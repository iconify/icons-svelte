<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iaoo27brh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iaoo27brh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bell-lightning" {...props}></Icon>
